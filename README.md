# AES-128 performance on an ARM64 MacBook

**Python · cryptography · Performance testing · December 2026**

Does the fastest AES mode for a 10 MiB message still lead at 1 KiB? I timed encryption and decryption with ECB, CBC, CTR, and GCM on my MacBook. **CTR led both operations at 1 MiB and 10 MiB.** At 1 KiB, ECB led encryption and CTR led decryption.

[Explore the interactive chart on my portfolio](https://yammany-rollins.vercel.app/#aes) · [Download the summary data](https://yammany-rollins.vercel.app/aes-results.csv)

![AES throughput in MiB per second for three message sizes. Exact values are listed in the table below.](aes-throughput.gif)

*Each frame uses a scale suited to that message size. Compare the printed values across frames.*

## What the averages missed

One 1 KiB CTR encryption took **91.17 microseconds**. The median was **11.21 microseconds**, and the mean was **14.08 microseconds**. With small inputs, one slow run can noticeably affect the reported throughput. That’s why I kept the individual timings alongside the averages.

## How I measured performance

- I used Python 3.9.6 and the `cryptography` library on an ARM64 MacBook. I ran three warm-ups per mode and size, then shuffled the mode order during 30 timed trials.
- I timed each operation with `time.perf_counter_ns()`. The measurements included cipher setup, IV or nonce generation, padding, and tag verification where applicable. Input generation and file access were outside the timer.
- I compared each decrypted message with the original. **All 360 round trips matched.**
- I divided the input size in MiB by the mean elapsed time in seconds for each operation.

## Measured throughput

All values are in MiB/s. These measurements describe one machine and software setup. Throughput alone does not determine which mode suits an application.

| Input | Mode | Encryption | Decryption |
| --- | --- | ---: | ---: |
| 10 MiB | ECB | 10,008.60 | 8,224.11 |
| 10 MiB | CBC | 2,009.14 | 7,876.51 |
| 10 MiB | CTR | 15,522.50 | 16,178.25 |
| 10 MiB | GCM | 10,056.86 | 10,228.14 |
| 1 MiB | ECB | 9,500.06 | 8,257.64 |
| 1 MiB | CBC | 1,614.88 | 7,940.36 |
| 1 MiB | CTR | 11,541.61 | 12,027.66 |
| 1 MiB | GCM | 7,542.43 | 7,789.76 |
| 1 KiB | ECB | 126.71 | 140.18 |
| 1 KiB | CBC | 76.53 | 126.46 |
| 1 KiB | CTR | 69.35 | 143.23 |
| 1 KiB | GCM | 82.25 | 123.88 |

This is a summary of my individual research project at Montclair State University. The public repository contains the overview and animated chart.

[Yammany Rollins](https://github.com/yammanyrollins12712-eng)
