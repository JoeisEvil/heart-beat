# Heart Breaker

A single-file sample sequencer. Each **heart** owns a sample and grows a circuit of nodes; walkers step through the circuits every 16th note, playing slices and following paths by chance.

Open `index.html` directly in a browser. Tone.js loads from cdnjs. No build step.

## Controls

| action | effect |
|---|---|
| space | pause |
| bpm slider | global tempo |
| esc | deselect |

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
