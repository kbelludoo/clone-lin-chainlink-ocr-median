# clone-lin-chainlink-ocr-median

Experimental **LIN** clone of Chainlink OCR `OffchainAggregator.transmit`
sorted-observation median + min/max bound (uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [smartcontractkit/libocr](https://github.com/smartcontractkit/libocr) `7112dc75ac4720640a4aa9816ded8fc2ee398f7c`
  - `contract/OffchainAggregator.sol` sha256 `9d32021813adb12add6c68dc733a1a9da19a46dae129574605516a2394d9c0c3` blob `92beb4771d50b1d6a81b2e8b88c58648b9e61e2f`
  - License MIT. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_chainlink_ocr_median.lin`](src/lin_chainlink_ocr_median.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/chainlink_ocr_median_c11.c`](test/oracles/chainlink_ocr_median_c11.c)
- **Transpilable kernel:** [`test/oracles/chainlink_ocr_median_kernel.c`](test/oracles/chainlink_ocr_median_kernel.c)
- **Proofs (lin-open only):** `examples/chainlink_ocr_median/` and `make chainlink-ocr-median-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet int192. Not a production OCR aggregator.

Named goldens (uint64-scale):

| id | inputs | result |
|---|---|---|
| median5 | 8,9,10,11,12 | **10** |
| even n=4 | 8,9,10,11 | **10** (Solidity `n/2` index, not an average) |
| median3 | 8,10,12 | **10** |
| unsorted | 12,9,10,11,8 | **ok=0** |
| too few | n=5 f=3 | **ok=0** |
| out of range | median=10 min=20 | **ok=0** |
| transmit f=2 | 8..12 min=1 max=100 | **10** |
| ETH/USD 8dec-scale | 1999e8..2003e8 | **200100000000** |

Observations / `f` / min / max are arguments
(Solidity uses `s_hotVars` SLOADs, `ecrecover`, `keccak256`, and `emit NewTransmission`).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from Ethena sUSDe vest.

## Reproduce proofs (in lin-open)

```
make chainlink-ocr-median-proof
```

## Not claimed

Int192 / mainnet aggregator SLOADs / actual `ecrecover`, `keccak256`, `assembly` or `configDigest`.
LIN replacing Chainlink, OCR, or the EVM. TVL or dollar savings. zk soundness.
Hidden HotVars SLOADs. Data Streams.
