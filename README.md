# Heart Beat

A single-file ambient sound app. Draw polygons, each one gets a playhead that walks its perimeter and plays notes in A minor based on vertex height. Playheads crossing other shapes' edges trigger percussion.

Open `index.html` directly in a browser. Tone.js loads from cdnjs. No build step.

## Controls

| action | effect |
|---|---|
| click | place a point (snaps to a pitch row) |
| click first point / enter | close the shape (needs 3+ points) |
| drag a point | move it (stays locked to a pitch row) |
| esc | cancel draft |
| backspace | undo last point, or remove last shape |
| space | pause (shapes and rhythm) |
| shift-click a shape | open its effects panel (chorus, delay, volume, pan); shift-click empty space or esc to close |
| bpm slider | tempo shared by shapes and the rhythm view |
| clear | remove all shapes |
| tab | switch between shapes view and rhythm view |

Each edge is worth a whole number of beats (length ÷ 60px, rounded, minimum 1), shown beside it; the playhead takes exactly that many beats to travel the edge, and its note lasts that long. Shapes start on the next beat after closing, so everything stays in time with the rhythm view.

### Rhythm view

Each **heart** owns a sample, cut into 16 slices, and the circuit of nodes grown from it. Every 16th note, each heart's walker plays its current node's slice, then each outgoing path rolls its chance; one passing path is picked at random and followed, and if none pass the walker returns to its heart. All hearts run at once, layered over each other. Paths only connect nodes within the same circuit.

| action | effect |
|---|---|
| + heart | add a new heart (empty until you load a sample) |
| drop audio file on a node | load it into that node's heart |
| drop audio file elsewhere | load into the first empty heart, or create a new heart there |
| heart panel: sample | load / replace that heart's sample |
| heart panel: bars | how many bars the sample is (1/2/4/8); sets the sample's own bpm |
| heart panel: vol | that heart's level |
| tempo button | how slices follow the global bpm: **off** (original speed), **pitch** (sped up/slowed like a sampler, pitch shifts), **grain** (granular stretch, pitch stays, some smearing) |
| vol slider | overall rhythm level |
| drag from a node to empty space | grow a tendril: new node + path |
| drag from a node to another node in its circuit | connect them with a path |
| option-drag a node | move it |
| click a node | edit its slice, gate (% of the slice that plays) and play mode |
| play: gated / full slice | gated slices are cut by the next step; full slice plays the whole slice, ignoring gate, and rings over later steps (dashed ring) |
| click a path | edit its chance |
| click the waveform | assign that slice to the selected node |
| backspace | delete selected node or path; deleting a heart removes its whole circuit (the last heart can't be deleted) |

When more than one heart exists, selecting anything dims the other circuits, and the waveform strip shows the selected circuit's sample.

## Structure

The file has three parts: a small amount of markup and CSS, an audio graph built with Tone.js, and a canvas loop that drives both drawing and sound.

### Markup and style

Full-viewport canvas, help block top-left, speed slider and clear button bottom-left, and a "click to begin" overlay. Black on white, monospace. The overlay exists because browsers refuse to start audio until the user clicks something.

### Canvas setup (lines 40–48)

The canvas is sized to the window multiplied by `devicePixelRatio`, then the context is scaled back down with a transform. The rest of the code thinks in CSS pixels while lines stay crisp on Retina.

### Pitch tables (lines 50–56)

```js
const DEGREES = [0, 2, 3, 5, 7, 8, 10];
const midiAt = (i, base) => base + 12 * Math.floor(i / 7) + DEGREES[i % 7];
```

The scale is stored as semitone offsets of natural minor. Index 0 is the root, index 7 is the root an octave up. Dividing by seven gives the octave, the remainder gives the degree. MIDI 45 is A2, MIDI 33 is A1, so `NOTES` and `PERC` are the same scale one octave apart. Tone converts each MIDI number to a note name string like `"C4"`, which is what the synths accept.

`noteIndex(y)` inverts y (canvas y grows downward), scales into 22 bands (A2..A5), and clamps so a point at the very edge can't index past the table.

### Audio graph (lines 58–85)

Signal chain, from the speakers backward:

- `Limiter(-2)` on master so stacking many shapes doesn't clip.
- `Reverb` with 9s decay, 55% wet. All melodic voices go straight into this. This is where most of the ambient character comes from.
- `FeedbackDelay` (dotted eighth, 40% feedback) feeding the reverb. Only the drum goes through it.
- `MembraneSynth` for all percussion. A sine with a fast downward pitch sweep; with a very short pitch decay and three octaves of sweep it sounds like a soft wooden knock rather than a kick.
- One `PolySynth(Tone.Synth)` per shape, created on close. Each new shape cycles through `sine`, `triangle`, `fatsine`, `fattriangle`. The "fat" types are three detuned copies spread across a few cents, giving chorus-like width on every other shape. Envelope: 0.6s attack, 3s release, volume -18 dB.

Polyphony matters because a note is released at the next vertex, and its 3s tail must overlap the next note without being cut.

`hit(y)` (lines 81–85) guards against Tone's monophonic synths throwing when two attacks are scheduled at the identical time. Multiple crossings in one frame are spaced 12ms apart.

### Perimeter geometry (lines 97–118)

Each shape stores:

- `pts` — vertices in click order
- `cum` — cumulative distance along the perimeter to each vertex, e.g. `[0, 210, 380, 590]`
- `L` — total perimeter including the closing edge
- `s` — playhead position as a distance along the perimeter
- `synth` — its voice

`pointAt(p, s)` wraps `s` into range with the double-modulo trick (handles negatives), scans for the first `cum` entry larger than `s` to find the edge, and lerps. The closing edge from the last point back to the first is a special case since it has no `cum` entry, which is why `n - 1` is the default edge index and its length uses `L`.

### Segment intersection (lines 120–129)

Standard parametric form. Each segment is a point plus a direction vector. The denominator is the 2D cross product of the two directions; near zero means parallel. `t` is how far along the playhead's step the crossing lies, `u` how far along the other shape's edge. Both must be within 0..1.

Deliberate detail: `t` uses strict `<=` at zero. The playhead's step starts exactly where the last one ended, so an open interval at the start prevents the same crossing being counted twice across two frames.

### The advance step (lines 138–164)

The heart of the file. Per shape, per frame:

1. Compute old position `s0` and new position `s1 = s0 + speed * dt`. `s1` is left unwrapped so it can exceed `L`.
2. For each vertex, find the first occurrence of its distance that comes strictly after `s0` by adding whole laps:

   ```js
   let cc = c + Math.ceil((s0 - c) / p.L) * p.L;
   if (cc <= s0) cc += p.L;
   while (cc <= s1) { events.push({ c: cc, i }); cc += p.L; }
   ```

   If that occurrence is at or before `s1`, the playhead passed the vertex this frame. The `while` handles passing the same vertex twice in one frame at very high speed.
3. Sort events by distance. Each one triggers its note and is inserted into the path polyline.
4. Wrap `s1` back into range.
5. Build the path the playhead actually took this frame: start point, any vertices passed, end point. This matters because cutting a corner would produce false or missed crossings.
6. Test each piece of the polyline against every edge of every *other* shape. Each intersection triggers a drum hit pitched by the crossing's height. Self-intersections are skipped by design.

Note duration (`triggerNote`, line 133) is edge length divided by speed, which is exactly how long the playhead takes to reach the next vertex. That's what makes the note belong to the edge rather than the corner.

Each trigger pushes a pulse into `pulses` so the draw step can show an expanding ring.

### Input (lines 166–210)

The canvas click handler has three branches: close if within 12px of the first point with 3+ points down, ignore a click within 4px of the last point, otherwise add. Ignoring near-duplicates prevents zero-length edges, which would divide by zero in the lerp.

Removing a shape calls `releaseAll()` before `dispose()`. Without the release the audio nodes would be torn down mid-note and click.

### Drawing (lines 212–256)

Each frame clears and repaints: faint pitch guide lines with note labels on the right (octave boundaries slightly darker), closed shapes with a very light fill and black outline, the in-progress draft with a dashed line to the cursor (snapping to the first point when close), fading pulse rings, and finally each playhead as a black dot with a white halo so it stays visible over lines.

### Frame loop (lines 258–266)

Delta time is capped at 50ms. When a tab is backgrounded the browser stops animation frames entirely, so the first frame back could otherwise report minutes of elapsed time and fire hundreds of events at once.

## Design notes and possible tuning

- Playhead direction follows click order, so drawing clockwise vs counter-clockwise changes the melody.
- Speed is global. Per-shape speed would give more polyrhythm control but needs a UI decision.
- Larger shapes loop slower (constant px/s), so several shapes drift in and out of phase.
- Timing is tied to `requestAnimationFrame`, so note onsets jitter by up to a frame. Inaudible for ambient use; a tighter version would schedule events ahead on `Tone.Transport`.
- Pitch mapping is relative to window height, so resizing the window changes which notes existing vertices play.
