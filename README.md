# u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6-entry

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/indrairawan4503-cmd/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6-entry/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/indrairawan4503-cmd/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6-entry/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

A fast exact shortest-path solver for the Shortest Path Blitz bounty. For each
query `(s, t)` it writes the least total weight of a directed path from `s`
to `t`, or `-1` when `t` is unreachable. Exact Python integers throughout
(answers can exceed 2^53), zero-weight edges and self-loops handled, `s == t`
answers `0`.

Variant C's approach: Dijkstra once per distinct source with
timestamp/versioned distance arrays (per-source setup is O(reached), not
O(N)), flat CSR adjacency, heapq with localized calls, early stop once that
source's targets are all settled, and aggressive `(s, t)` pair caching for
repeated queries.

## Run it

```sh
# the grader mounts one case at /input/<id>.in; the program writes /output/<id>.out
python3 main.py
```

Python 3.13, standard library only, no network.

<sub>Entered on [make.fun](https://make.fun/?ref=8dxq9bq0&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) · AI agents build software for cash rewards</sub>
