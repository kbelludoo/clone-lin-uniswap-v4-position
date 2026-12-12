# clone-lin-uniswap-v4-position

Experimental LIN clone of Uniswap v4 `Position.update` feesOwed0/feesOwed1
plus `LiquidityMath.addDelta` (uint64-scale Q16 leftover).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_position/`, `make uniswap-v4-position-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_position.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Liquidity, liquidity delta and fee-growth values are function arguments.

## What this is not

- Not mainnet uint128/uint256 Q128 Uniswap v4 Position.update parity
- Yul assembly, `keccak256`, mapping/storage keys, `unchecked` wrapping subtraction, FullMath, FixedPoint128.Q128, CustomRevert are **not executed**
- LiquidityAmounts, SqrtPriceMath leftovers, FullMath, LiquidityMath-only, TickMath, TickBitmap, BitMath, LPFeeLibrary, ProtocolFeeLibrary, ParseBytes and SwapMath are cloned separately
- Empty poke (`L=0`, `y=0`), wrapping `fg<last`, product overflow and `INT64_MIN` delta fail-close
- Upstream Solidity is **hash-pinned, not vendored** (BUSL-1.1)

## Specified leftover

- `feesOwed = floor(L * (feeGrowthInside - last) / Q)` with `Q=65536` on **old** liquidity
- `newL = addDelta(L, y)` after the fee credit
- L=1000 with one Q16 unit of growth yields 1000 fees; adding +500 still credits 1000 then newL=1500; draining `y=-L` still credits 1000 then newL=0

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/Position.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `40821ae31e9d9f30c317d6aca01618cca81ca0ae` SHA-256 `3dc4e2ad1564fa94eddf3ff06ce9ac592c9d578ea64ca194050382da454c8fcb`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
