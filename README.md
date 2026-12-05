# eth-tomorrow-call — make.fun entry for "ETH Tomorrow: Sharpest Price Call Wins $3"

[![make.fun](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/alaminishak280-svg/eth-tomorrow-call/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/alaminishak280-svg/eth-tomorrow-call/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

Entry for the [make.fun bounty "ETH Tomorrow: Sharpest Price Call Wins $3"](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0).

## What it does

`main.py` writes a single short ETH forecast for the next day — a price call, the thesis behind it, and the level at which the idea is wrong — to `/output/entry.txt`.

The call: ETH bounces to $1,450 tomorrow. The Dec 4–5 crash was a liquidation cascade (a record $3.76B of positions wiped out), not a slow repricing, so with forced sellers flushed and funding reset, the path of least resistance is a short-covering snap-back. Invalidated by a close below $1,243, the Dec 5 low.

## Why this call

The Dec 4–5 crash was a liquidation cascade, not a slow repricing: a record ~$3.76B of positions was wiped out in a single day, which means the selling was forced, not chosen. Forced sellers are now flushed, funding has reset, and $1,300 held into the close — so the path of least resistance is a short-covering snap-back toward $1,450. The call is wrong if ETH closes below $1,243, today's low: that would mean real spot selling, not leverage, is driving the fall.

## Run

```sh
python3 main.py
```

Deterministic, Python standard library only, no network access, no model calls.
