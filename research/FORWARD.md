# Forward test

The study in docs/STUDY.md was run on candles recorded up to 10 October 2026 09:00 UTC. This file is what
happened next. Every hour a scheduled job appends the new Bitget candles, replays the house with nothing
changed, and counts here only the calls it published before their outcome existed. Nothing is tuned on
what this finds. It only keeps score.

Updated 2026-12-02 08:56 UTC. Candles on file through 2026-12-02 08:00 UTC.

| | Live calls | Test set (study) |
| --- | ---: | ---: |
| Calls graded | 241 | 1,175 |
| Calls waiting for a bell | 1 | |
| Moves that held | 61.0% | 63.6% |
| Prices inside the 80% range | 72.2% | 78.2% |
| Points a call | 0.89 | 1.51 |
| Move after the call, basis points | -1.8 | -3.9 |
| Timing rule against half and half, basis points | 0.0 | 0.0 |
