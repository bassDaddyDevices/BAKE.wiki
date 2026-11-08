# Pairwise convolution

**Goal:** one sound (the *carrier*) against every file in a folder (the *modulators*), one result file each. This is the Batch Node Family's Pairwise Convolver; it is a patch, not a node (D-073).

## Steps

1. **Audio** with the carrier → **Convolver** `in`.
2. **Batch Audio** with the folder of modulators → **Convolver** `ir`. Each pass of the batch convolves the carrier with the next file.
3. **Convolver** → **Batch Bake**. With Naming on Source Name, each file is named after its modulator (`hall.wav`, `plate.wav`…).

## The spec's controls

| Spec | Where it is |
|---|---|
| Convolution Depth | the Convolver's **Mix** (Page 2: modulatable) |
| Carrier Gain, Modulator Gain | a **Gain** node before `in` or `ir` |
| Frequency Normalization | the Convolver's **Normalize IR** setting |
| Trim, pre-delay, stretch, reverse the modulator | the Convolver's IR settings |

## Variants

- **Cross-synthesis:** the same wiring into **Spectral Resynthesis**'s second input, with a cross mode.
- **Vocoding:** carrier into the **Vocoder**'s carrier, the Batch Audio into its modulator.
- **Swap the roles:** the Batch Audio on `in` and one impulse response on `ir` runs a folder through one space.
- **Every pairing of two folders:** a **Combinatorial Matrix** can't convolve, but two Batch Audios on the Convolver's two inputs play their files side by side (pass *n* pairs file *n* of each).

## Gotchas

- Long modulators make long files: the output is carrier + IR − 1 frames.
- With Normalize IR off, a loud IR makes a loud result; put a Limiter or Bake's Clean Up after it.

Tested by `PairwiseConvolutionTests`: one carrier against three IRs gives three files, each identical to that carrier and IR baked alone.
