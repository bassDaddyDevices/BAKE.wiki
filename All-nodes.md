Every node in BAKE's Add Node menu, by group, with what it does in a line. Each name opens its own page: inputs, outputs, every control with its range and default, and what can be modulated.

New to batches? [How batches work](How-batches-work) explains passes, routers and gathers.


## In & Out

| Node | What it does |
|---|---|
| [Audio](Audio) | Plays an audio file into the patch: crop it, loop it, set its gain. Most chains start here. |
| [Generator](Generator) | Makes noise: white, pink, brown, blue, violet, dust (sparse random clicks) and more, at a set Length and Level, mono or stereo. |
| [Preview](Preview) | Renders the chain up to this point and plays it, so you can listen anywhere without baking a file. |
| [Bake](Bake) | Writes what reaches it to a WAV file: 16-bit, 24-bit or 32-bit float, optionally with a wavetable chunk for Serum or Vital, and optional Clean Up (trim silence, fades, remove DC, normalize). |

## Batch

| Node | What it does |
|---|---|
| [Batch Audio](Batch-Audio) | Plays a folder of audio files, one file per pass of a batch. Everything after it runs once for each file. |
| [Large Audio Processor](Large-Audio-Processor) | Cuts one long recording into slices (at transients, by musical length, or every few seconds) and plays one slice per pass. |
| [Photo Booth](Photo-Booth) | Takes a snapshot of its input at every trigger (a Clock, LFO, Logic…, or every 1/4 at its own BPM when nothing is wired). Each chunk becomes a pass of the batch. |
| [Concatenate](Concatenate) | Joins its inputs end to end (In 1, then In 2, …), with gaps or crossfades. In a batch it also joins every pass: each file's inputs in order, then the next file's. What comes after it runs once, on the joined result. |
| [Corpus Scatter](Corpus-Scatter) | Scatters every pass of a batch along one timeline (random, even or Euclidean timing), with pitch and pan variation. The same Seed gives the same result. |
| [Ensemble Averager](Ensemble-Averager) | Averages the spectra of every pass of a batch into one sound: 200 snares in, one composite snare out. Mean, Median or Geometric; lined up by Start, Onset or Peak. |
| [Combinatorial Matrix](Combinatorial-Matrix) | Layers inputs A, B and C. In a batch, every combination of the files on A, B and C becomes its own pass: 10 × 10 × 10 = 1 000 files. |
| [For Each Splitter](For-Each-Splitter) | Sends each file of a batch down one or more of its outputs: Broadcast, Round-Robin, Odd/Even or Blocks. A Batch Bake behind an output writes only the files sent its way. |
| [Spectral Sorter](Spectral-Sorter) | Measures each clip (brightness, loudness, pitch or decay) and sends it to Low, Mid or High. With a Batch Bake on each output, a folder sorts itself into three. |
| [Merry-Go-Round](Merry-Go-Round) | Deals each file of a batch to one output in turn: Forward, Ping-Pong, Random or a typed Pattern, Hold files at a time. |
| [Batch Conform](Batch-Conform) | Stretches and repitches every file to a Target BPM and Key. It reads the tempo and key from the file name when it can (128bpm, Am), otherwise it detects them. |
| [Batch Bake](Batch-Bake) | Writes one file per pass of a batch, named after the source, numbered (Kick_001), or with random words. Clean Up is optional. |

## Effects › Filters

| Node | What it does |
|---|---|
| [Filters](Filters) | A resonant filter: low-pass, high-pass, band-pass or notch, with Drive and slopes up to 96 dB/oct, in Minimum (IIR) or Linear (FIR) phase. |
| [Dual Filter](Dual-Filter) | Two filters, Alpha and Beta, with Spread between their cutoffs, Morph between them, and a built-in LFO. |
| [Resonator](Resonator) | A bank of tuned resonant bands that rings at a Root pitch and its partials; Inharmonicity bends them toward bells and metal. Runs on the GPU. |

## Effects › Distortion

| Node | What it does |
|---|---|
| [Distortion](Distortion) | Soft or hard clipping with Drive, Ceiling and Mix, oversampled to keep it clean. |
| [Redux](Redux) | Lo-fi degradation: bit reduction, downsampling, sample-and-hold and bitwise modes. |
| [Waveshaper](Waveshaper) | Bends the waveform through a curve (tanh, arctan, sine, Chebyshev, asymmetric and more), with Drive and Bias. |
| [Wavefolder](Wavefolder) | Folds the waveform back on itself as it gets louder, for rich, buzzy harmonics: triangle or sine folds, up to 8 stages. |
| [Derivative Distortion](Derivative-Distortion) | Distorts a sound's movement rather than its peaks, by limiting how fast and how sharply the waveform can change. |
| [Residual Explosion](Residual-Explosion) | Simplifies the sound (fewer bits, or quiet samples removed) and turns up what was thrown away; Body blends the original back in. Runs on the GPU. |
| [Sub-Harmonic Synth](Sub-Harmonic-Synth) | Adds tones one and two octaves below the pitch it tracks, for weight under basses and kicks. |
| [Tape Degrade](Tape-Degrade) | Wow, flutter, saturation, hiss and dropouts, like a worn tape machine. |
| [Adaptive Clipping](Adaptive-Clipping) | A clipper that holds peaks at its Threshold and lets go smoothly, with a hard or soft knee, look-ahead and makeup gain. |

## Effects › Dynamics

| Node | What it does |
|---|---|
| [Compressor](Compressor) | Compressor, expander or gate, with a sidechain input, peak or RMS detection, stereo or mid/side linking and sidechain filters. |
| [Limiter](Limiter) | A look-ahead limiter that keeps peaks under the Ceiling, oversampled to catch peaks between samples. |

## Effects › Modulation FX

| Node | What it does |
|---|---|
| [Phaser](Phaser) | A sweeping phaser with its own LFO: Center, Width, Rate, Depth and Feedback, 2–24 stages. |
| [Flanger](Flanger) | A short modulated delay with feedback, for jet-plane sweeps. |
| [Chorus / Ensemble](Chorus-Ensemble) | Several detuned, delayed voices for width and shimmer: Detune, Spread, 2–8 voices. |
| [Frequency Shifter](Frequency-Shifter) | Shifts every frequency up or down by the same number of hertz (not a pitch shift), for metallic and detuned sounds. Up and Down have their own outputs. |

## Time

| Node | What it does |
|---|---|
| [Delay](Delay) | Echoes with Feedback, Damping, Ping-Pong, several Taps, Pitch per Repeat and Freeze. |
| [Convolver](Convolver) | Puts a sound in the space (or texture) of another: wire an impulse response into IR, or leave IR empty to convolve the sound with itself. |
| [Reverb](Reverb) | A feedback-delay-network reverb: Size, Decay, Damping, Diffusion, separate low and high decay, and Freeze. |
| [Granular Cloud](Granular-Cloud) | Chops the input into tiny grains and sprays them into a cloud: Grain Size, Density, Spray, pitch and stereo spread, reverse chance. |
| [Temporal Shatter](Temporal-Shatter) | Keeps each attack as it is and stretches what follows, by huge factors if you like, as grains or as tape. |
| [Half Time](Half-Time) | Slows the sound to half speed or less, as tape (repitched) or keeping pitch (granular). Modulate Speed for tape stops. |
| [Beat Repeat](Beat-Repeat) | Ableton-style beat repeat with its own tempo: grabs a slice and repeats it, down to buzzy 1/2048 grids, with pitch, decay and chance. |
| [Looper](Looper) | Loops a slice of the input at each bang (or every few ms) until the next one. |
| [Stutter](Stutter) | Micro-repeats on each bang (or every few ms): Size, Repeats, Shrink, Decay, pitch and pan drift, Reverse. |
| [Step FX](Step-FX) | A step sequencer of effects, Effectrix-style: each step is Pass, Stutter, Reverse, Tape Stop, Half Time or Gate. Click the card's cells to edit. |
| [Stretch](Stretch) | Time-stretches without changing pitch, or shifts pitch without changing length, up to 1000×. |
| [Reverse](Reverse) | Plays the sound backwards, with Mix. |

## Spectral

| Node | What it does |
|---|---|
| [Vocoder](Vocoder) | A channel vocoder: the modulator's spectrum shapes the carrier, with Bands, Formant Shift, Attack and Release. |
| [Spectral Resynthesis](Spectral-Resynthesis) | Rebuilds the sound from its partials (sines plus noise): tilt, pitch, stretch, crystallize. With a second input: cross-synthesis, morph, splice or swap noise. |
| [Fractal Filter](Fractal-Filter) | Carves a self-similar spectral mask (Cantor, Mandelbrot, Julia, Koch and more) into the sound. Runs on the GPU. |
| [OTFT Compressor](OTFT-Compressor) | Over-the-top spectral compression: every frequency bin gets its own upward and downward compressor, for extreme flattening and detail. |

## Wavetable

| Node | What it does |
|---|---|
| [Single Cycle](Single-Cycle) | Generates single-cycle waveforms (Wavetable mode) or a playable oscillator, from shapes and harmonics with Warp and Morph. |
| [Wavetable Factory](Wavetable-Factory) | Builds a wavetable from the cycles fed into it; Bake writes it in a form Serum and Vital read. |

## Routing

| Node | What it does |
|---|---|
| [Mixer](Mixer) | Mixes any number of inputs (they grow as you wire, up to 16) with a master Gain. |
| [Gain / VCA](Gain-VCA) | Gain in dB; wire a control into Amount for tremolo (VCA) or ring modulation. |
| [Utility](Utility) | The handy box: gain, balance, polarity, mono, fades, DC removal, normalize, and trimming or padding either end. |
| [Switch](Switch) | Sends the audio to the next of its 2–8 outputs at each bang on Advance, with short crossfades: forward, ping-pong, random or a typed pattern. |
| [Channel Splitter](Channel-Splitter) | Splits a multichannel signal into mono outputs, one per channel. |
| [Channel Merger](Channel-Merger) | Merges mono inputs into one multichannel signal. |
| [Frequency Splitter](Frequency-Splitter) | Splits the sound into 2–5 frequency bands, each on its own output. |
| [Mid/Side Encoder](Mid-Side-Encoder) | Turns left and right into Mid (the centre) and Side (the width). |
| [Mid/Side Decoder](Mid-Side-Decoder) | Turns Mid and Side back into left and right. |
| [Feedback](Feedback) | Feeds a chain's output back into its input, with Delay, Drive and always-on saturation, so loops stay safe. |

## Modulation

| Node | What it does |
|---|---|
| [LFO](LFO) | A low-frequency oscillator: sine, triangle, saw, square or sample-and-hold, free-running or synced to a Clock. |
| [Random](Random) | Random values over time (stepped, smooth, or a random walk), uniform, Gaussian or coin-flip, at a Rate or on each trigger. |
| [Sample & Hold](Sample-Hold) | Samples a signal at each trigger (or at a Rate) and holds it, with glide. |
| [Macro](Macro) | One dial that drives many controls at once, each with its own depth, curve and range. Inside a Custom Node it becomes a control on the card. |
| [Envelope](Envelope) | An ADSR envelope fired by bangs (or every few ms): one-shot, gate or classic. |
| [Envelope Follower](Envelope-Follower) | Turns the loudness of an audio signal into a control signal, with Attack and Release. |
| [Pitch Follower](Pitch-Follower) | Tracks the pitch of an audio signal as a control, with a Confidence output that works as a gate. |
| [Transient Detector](Transient-Detector) | Sends a bang at every hit in an audio signal, plus how strong it was: energy, spectral flux or high-frequency detection. |
| [Feature Follower](Feature-Follower) | Follows a spectral feature (brightness, noisiness, flux, rolloff, bandwidth or zero crossings) as a control signal. |
| [Clock](Clock) | Sends bangs at a BPM and division (1/1–1/64, dotted, triplet). It drives LFOs, envelopes, Switch, Stutter, Photo Booth and more. |
| [Math](Math) | Combines two controls: add, subtract, multiply, divide, absolute, invert or modulo, with Scale and clamping. |
| [Logic](Logic) | Turns controls into 0 or 1: threshold, AND, OR, XOR or NOT, with hysteresis and hold. |
| [Quantizer](Quantizer) | Snaps a control to the notes of a scale (chromatic, major, minor, pentatonic) from a Root, with glide. |

75 nodes. Pages are generated from the code (`Tools/wiki/node_pages.py`), so they match what the app shows.
