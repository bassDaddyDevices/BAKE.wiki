Loops a slice of the input at each bang (or every few ms) until the next one.

**Add Node:** Time  
**Inputs:** In (audio, required), Trigger (control)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mode | Repeat · Once | Repeat |  |  |
| Every | 10 to 30 000 ms | 2000 ms | ✓ | when Mode is Repeat |
| Start | 0 to 1 | 0 |  | when Mode is Once |
| Length | 1 to 30 000 ms | 500 ms |  |  |
| Passes | 1 to 256 | 4 |  |  |
| Shrink | 0.5 to 2 × | 1 × |  |  |
| Direction | Forward · Reverse · Ping-pong | Forward | ✓ |  |
| Scrub | -2000 to 2000 ms | 0 ms | ✓ |  |
| Pitch | -24 to 24 st | 0 st | ✓ |  |
| Decay | 0 to 1 | 0 | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Keep | Whole · Loop | Whole |  | when Mode is Once |
| Pitch Drift | -12 to 12 st | 0 st | ✓ |  |
| Crossfade | 0 to 200 ms | 10 ms | ✓ |  |
| Snap | On · Off | On |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## Try

A Clock on Trigger loops a fresh slice every beat.

## See also

- [All nodes](All-nodes)
