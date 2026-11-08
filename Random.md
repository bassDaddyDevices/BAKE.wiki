Random values over time (stepped, smooth, or a random walk), uniform, Gaussian or coin-flip, at a Rate or on each trigger.

**Add Node:** Modulation  
**Inputs:** Trigger (control)  
**Outputs:** Out (control)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mode | Random · Walk | Random |  |  |
| Interpolation | Stepped · Linear · Cosine · Cubic | Stepped |  |  |
| Rate | 0.01 to 2000 Hz | 4 Hz | ✓ |  |
| Min | -1 to 1 | -1 | ✓ |  |
| Max | -1 to 1 | 1 | ✓ |  |
| Step Size | 0 to 1 | 0.15 |  | when Mode is Walk |
| Smooth | 0 to 5000 ms | 0 ms | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Distribution | Uniform · Gaussian · Coin | Uniform |  | when Mode is Random |
| Trigger Glide | 0 to 5000 ms | 50 ms |  |  |
| Seed | 0 to 999 999 | 0 |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
