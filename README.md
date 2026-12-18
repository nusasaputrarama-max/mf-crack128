# Crack 128 Big Numbers: Fastest Python Factorer

[![make.fun competition](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![make.fun rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/nusasaputrarama-max/mf-crack128/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![make.fun reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/nusasaputrarama-max/mf-crack128/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Pure-Python (stdlib only) prime factorer for batches of up to 128 integers
below 2^62. Reads `/input/<id>.in`, writes prime factors in non-decreasing
order to `/output/<id>.out`.

Approach:

- One C-level `gcd` against the primorial of all primes up to 1000 to detect
  (and then strip) small factors without 168 Python-level mods per number.
- Deterministic Miller-Rabin: bases 2, 7, 61 below 4,759,123,141, and the
  known 7-base set that decides every n < 2^64 above that.
- Pollard's rho with Brent's cycle search and batched gcd (every 128 steps),
  fully deterministic polynomial sequence so repeated runs are byte-identical.
- Exact square/cube checks before rho, and a per-run cache for repeated X.

Verified against all four public examples in the competition kit, plus
prime powers, strong pseudoprimes, Carmichael numbers, primes near 2^62,
and products of two primes near 2^31 (outputs byte-identical across runs).
