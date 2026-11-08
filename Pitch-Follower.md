Tracks the pitch of an audio signal as a control, with a Confidence output that works as a gate.

**Add Node:** Modulation  
**Inputs:** In (audio, required)  
**Outputs:** Out (control), Confidence (control)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Min Freq | 30 to 2000 Hz | 60 Hz | ✓ |  |
| Max Freq | 100 to 4000 Hz | 1000 Hz | ✓ |  |
| Glide | 0 to 500 ms | 15 ms | ✓ |  |
| Threshold | 0 to 1 | 0.6 | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Output | Log · Linear Hz · Note | Log | ✓ |  |
| When Unvoiced | Hold Last · Fall to Min · Zero | Hold Last | ✓ |  |
| Smoothing | Median · Path | Median |  |  |
| Glide Phase | Causal · Zero Phase | Causal |  |  |
| Resolution | 5 · 2 · 1 · 0.5 · 0.25 | 5 |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
