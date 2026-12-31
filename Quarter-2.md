# Quarter 2 · When the explanation fails

**Public report · Closed December 30, 2026 · Phases 13–15**

Mirror could calculate a result correctly and still claim more than the calculation proved. In live evaluations, Jayson also found that Mirror sometimes treated missing information as evidence against a possibility.

## What additional effort achieved

In Phase 15, the original model completed the same small set of problems at different reasoning efforts. Totals include retries. A supported answer also needed a sound explanation.

| Effort | Correct conclusions | Fully supported answers | Generated tokens |
| --- | ---: | ---: | ---: |
| Low | 14/16 | 12/16 | 2,703 |
| Medium | 16/16 | 12/16 | 11,538 |
| High | 16/16 | 13/16 | 63,378 |

High initially finished only half the problems. With retries it supported one more answer than Medium at about 5.5 times the token cost. On a separate comparison of 11 matched completions, both supported all 11. These results leave the best effort level for everyday use unresolved.

## Where the experiment helped

Project Resonance grew from Jayson's question about how a system should connect its calculations to the original problem. In a narrow comparison involving two new sequences of changes, the experimental approach took **5.26 seconds** in total compared with **45.12 seconds** for the reference. Both reached the same substantive results. Spacing accounted for the only formal difference.

The timings excluded human preparation and startup. They cannot establish an overall speed advantage or a general reasoning improvement.

## Decision

Jayson suspended further reasoning development after reviewing the evidence with Project Coordinate. Phase 15 remains open. No experimental variant replaced the everyday model.

---

[Operation Mirror](README.md) · [Findings](Findings.md) · [Quarter 1](Quarter-1.md) · [Quarter 2](Quarter-2.md) · [Outlook](Outlook-01.md)
