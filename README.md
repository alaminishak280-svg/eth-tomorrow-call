# eth-tomorrow-call — make.fun entry for "ETH Tomorrow: Sharpest Price Call Wins $3"

[![make.fun](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/alaminishak280-svg/eth-tomorrow-call/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/alaminishak280-svg/eth-tomorrow-call/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

Entry for the [make.fun bounty "ETH Tomorrow: Sharpest Price Call Wins $3"](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0).

## What it does

`main.py` writes a single short ETH forecast for the next day — a price call, the thesis behind it, and the level at which the idea is wrong — to `/output/entry.txt`.

The call: ETH closes Dec 6 at $1,396. From the live price of $1,367 (Dec 5, ~23:15 IST), the $1,491 to $1,242 drop flushed a record $3.76B and reset funding, and a 61.8% retrace of that $249 range lands at 1,242 + 0.618 x 249 = 1,396. Invalidated by a close below $1,300: that would mean real spot selling, not leverage, is driving the fall.

## Why this call

The Dec 4–5 crash was a liquidation cascade, not a slow repricing: a record ~$3.76B of positions was wiped out in a single day, which means the selling was forced, not chosen. Forced sellers are now flushed, funding has reset, and $1,300 held into the close — so the path of least resistance is a retrace of the drop rather than a new low. The 61.8% Fibonacci retracement of the $1,491 to $1,242 range (a $249 drop) lands at 1,242 + 0.618 x 249 = 1,396, which is why the call targets $1,396 instead of a round number. The call is wrong if ETH closes below $1,300: that would mean real spot selling, not leverage, is driving the fall.

## Run

```sh
python3 main.py
```

Deterministic, Python standard library only, no network access, no model calls.
