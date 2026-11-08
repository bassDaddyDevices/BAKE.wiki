A **bang** is a control signal rising through 0.5: the previous sample ≤ 0.5, this one > 0.5. Clock outputs bangs, and Envelope, LFO Reset, Stutter, Beat Repeat, Looper, Step FX, Switch and Logic read them.

- The last level is kept in the kernel's state (`previousTrigger`, `previousReset`), so a bang split across a chunk boundary still counts once ([chunk invariance](Chunk-invariance)).
- **Never run once:** with nothing on Trigger, timing nodes fire on their own **Every** timer from frame 0. That covers Stutter, Looper (Repeat mode), and Envelope (Repeat: Every). A modulated Every is followed by accumulating periods rather than dividing the frame, so changing the rate never makes it jump.
- There's no project tempo: tempo comes from a Clock node, or a node's own BPM.

Related: [modulation signal](Modulation-signal), [DSP engine](DSP-engine-C), node catalog.
