# Bloom Filter Math — Grand-Ultimate-BTC-Hacker

## False-positive equation

```
P_fp ≈ (1 − e^(−k·n/m))^k
```

- `m` = filter size in bits  
- `n` = elements inserted  
- `k` = hash functions per element  

## Filter sizes (per your spec)

- **8 GB**: `m = 8 × 2^32 × 8 bits`  
- **16 GB**: `m = 16 × 2^32 × 8 bits`

## False-positive rate at k = 20 (current code)

| n (elements) | P_fp @ m = 8×2³²×8 | P_fp @ m = 16×2³²×8 |
|---|---|---|
| 1,000,000 | 1.73 × 10⁻⁸³ | ~0 |
| 10,000,000 | 1.71 × 10⁻⁶³ | ~0 |
| 30,000,000 | 5.94 × 10⁻⁵⁴ | ~0 |
| 100,000,000 | 1.61 × 10⁻⁴³ | 1.58 × 10⁻⁴⁹ |
| 300,000,000 | 4.85 × 10⁻³⁴ | 5.15 × 10⁻⁴⁰ |

## Optimal k for minimum P_fp

| n | k_opt @ 8 GB | P_fp @ k_opt | k_opt @ 16 GB | P_fp @ k_opt |
|---|---|---|---|---|
| 30,000,000 | ~635 | ~10⁻¹⁹¹ | ~1,270 | ~10⁻³⁸² |
| 100,000,000 | ~1,905 | ~10⁻⁵⁷⁴ | ~3,810 | effectively 0 |
| 300,000,000 | ~635 | ~10⁻¹⁹¹ | ~1,270 | effectively 0 |

## Bloom build time (disk write only)

( Note you only write a BLF file ONCE; But first you need to run brain-flayer to collect the 100M valuable BTC addresses to feed to the blf creator )

| Write speed | 8 GB file | 16 GB file |
|---|---|---|
| NVMe (2,500 MB/s) | 0.05 min | 0.11 min |
| SATA SSD (500 MB/s) | 0.27 min | 0.53 min |
| HDD (150 MB/s) | 0.89 min | 1.78 min |
| Network / NFS (100 MB/s) | 1.33 min | 2.67 min |

## Key generation bottleneck

At 250 M keys/sec:

- 100M candidates: **0.40 sec**  
- 300M candidates: **1.20 sec**

GPU batch generation + CPU hand-off is the bottleneck, not bloom build time.

## Recommendation

For n ≤ 100M with k = 20, P_fp is already ~10⁻⁴³ at 8 GB. Doubling to 16 GB drops it to ~10⁻⁴⁹ — both are effectively zero. The constraint is not false positives; it's that `BH00`–`BH19` in `hex2blf/bloom8.h` are bit-shuffles of the same input, not independent hashes, so real-world P_fp is higher than the table above.

If hunting only >0.01 BTC addresses, prune the candidate list first (likely far fewer than 300M), then build a smaller bloom from that pruned set. Build time drops to seconds and GPU keygen remains the only meaningful bottleneck.
