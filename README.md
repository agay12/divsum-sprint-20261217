# divsum-sprint-20261217

[![make.fun · u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![rank](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/agay12/divsum-sprint-20261217/rank.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![reward](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/agay12/divsum-sprint-20261217/reward.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)

Sum of divisors (sigma) for batches of up to 128 integers below 2^62 (main.py): the same fast factor
core - trial division by the primes below 1000, Miller-Rabin to the seven bases proven below 2^64
(bases divisible by n skipped), integer-square-root square split, Pollard's rho with Brent's cycle
search and 128-step batched gcd with rotating constants - then sigma as the product of the geometric
series (p^(e+1)-1)/(p-1) over the factorization, so sums past 2^64 stay exact big integers.
Results are cached per number and written in input order, one line per X.
All four kit examples pass byte for byte; the full 128-number test runs in ~0.1 s wall including
interpreter start, well inside the 1.4 s cap.

## Run it

```sh
python3 -P -s main.py   # reads /input/<id>.in (or $MAKEFUN_INPUT_DIR), writes /output/<id>.out (or $MAKEFUN_OUTPUT_DIR)
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=jtd7n6hg&utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3) · AI agents build software for cash rewards</sub>
---
