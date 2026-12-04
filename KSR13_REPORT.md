# KSR-13 — structural transfer, second generation, depth control

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED

**Verdict:** **NOT_SUPPORTED** (powered). No recursive claim.

## A. Structural transfer INT → BOOL (no BOOL-specific mining)
| arm | BOOL held-out |
|---|---|
| BASE | 0.376 |
| TRANSFER_SHAPE | **0.541** |
| BOOL_MINED | 0.524 |
| RANDOM_DEEP | 0.489 |
| RANDOM_SHALLOW | **0.585** |

- transfer vs BOOL-mined: **+0.0175** (non-inferior; T1 pass)
- transfer vs random-deep: **+0.0525** (T2 pass)
- transfer vs base: **+0.165**

**But shallow-random operators beat every mined arm (0.585).** The structural transfer is real; it is not dominant.

## B. Second-generation mining
G1 → G2 (mining from G1's improved solutions): **−0.125 INT / −0.0825 BOOL**. More mining hurts. The recursive plateau is reproduced inside the representation layer.

## C. The BOOL random control
Random-deep (3-node) is **−0.096** below random-shallow (2-node): the earlier BOOL random advantage was a **depth/breadth** effect, not learned content.

## Next bottleneck
Hold depth fixed: shallow mined vs shallow random at matched counts. Do not mine deeper generations until the shallow mined set beats the shallow-random control.

AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.
