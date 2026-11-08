An ADSR envelope fired by bangs (or every few ms): one-shot, gate or classic.

**Add Node:** Modulation  
**Inputs:** Trigger (control)  
**Outputs:** Out (control)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mode | One-shot · Gate · Classic | One-shot |  |  |
| Attack | 0.001 to 10 s | 0.01 s | ✓ |  |
| Decay | 0.001 to 10 s | 0.1 s | ✓ |  |
| Sustain | 0 to 1 | 0.7 | ✓ |  |
| Release | 0.001 to 10 s | 0.3 s | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Curvature | Linear · Exponential | Exponential |  |  |
| Sustain Loop | Off · Attack Decay | Off |  | when Mode is Classic or Gate |
| Time Scale | 0.1 to 10 | 1 | ✓ |  |
| Repeat | Every · Once | Every |  |  |
| Every | 10 to 30 000 ms | 1000 ms | ✓ | when Repeat is Every |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
