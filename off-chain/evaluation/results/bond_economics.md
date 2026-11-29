# Bond economics

`python -m evaluation.bond_economics` - measured gas: a challenge costs 797,569 gas
(892,726 through commit-reveal).

**Fixed 0.01 ETH bond.** Challenging a false claim loses money above
**12.54 gwei** (11.2 gwei with commit-reveal), so at
ordinary L1 gas prices nobody has a reason to watch.

**Gas-scaled bond** (`max(MIN_BOND, 1,500,000 x basefee)`, what the engine enforces now): the bond
covers a challenge at any gas price, and stays profitable as long as the base fee at
challenge time is under **1.88x** the base fee at the claim
(1.68x with commit-reveal).

| gas price (gwei) | challenge cost (ETH) | fixed-bond profit (ETH) | gas-scaled bond (ETH) | gas-scaled profit (ETH) |
|---|---|---|---|---|
| 1 | 0.0008 | +0.0092 | 0.0100 | +0.0092 |
| 2 | 0.0016 | +0.0084 | 0.0100 | +0.0084 |
| 5 | 0.0040 | +0.0060 | 0.0100 | +0.0060 |
| 10 | 0.0080 | +0.0020 | 0.0150 | +0.0070 |
| 15 | 0.0120 | -0.0020 | 0.0225 | +0.0105 |
| 20 | 0.0160 | -0.0060 | 0.0300 | +0.0140 |
| 30 | 0.0239 | -0.0139 | 0.0450 | +0.0211 |
| 50 | 0.0399 | -0.0299 | 0.0750 | +0.0351 |
| 75 | 0.0598 | -0.0498 | 0.1125 | +0.0527 |
| 100 | 0.0798 | -0.0698 | 0.1500 | +0.0702 |
| 150 | 0.1196 | -0.1096 | 0.2250 | +0.1054 |
| 200 | 0.1595 | -0.1495 | 0.3000 | +0.1405 |

## When is daily monitoring affordable?

TrustTier's decision gas per position-day comes from `hf_baseline.json`
(320,374 gas, vs 1,005,895 for always-zk). At
ETH = $3,000, the smallest debt for which a year of daily decisions costs
under 0.5% of the debt:

| network | TrustTier $/position/year | min. debt | always-zk $/position/year | min. debt |
|---|---|---|---|---|
| Ethereum L1 (20 gwei) | $7,016.19 | $1,403,238 | $22,029.10 | $4,405,820 |
| Ethereum L1 (5 gwei) | $1,754.05 | $350,810 | $5,507.28 | $1,101,455 |
| Rollup (0.05 gwei effective) | $17.54 | $3,508 | $55.07 | $11,015 |

On L1 the scheme only pays for large positions (or a slower cadence, e.g.
re-deciding Tier-0 positions weekly); on a rollup it is cheap enough for
ordinary retail positions. That is the deployment target this analysis argues for.
