## Calc
Calc command with most options used

`blkar calc FILE_SIZE --sbx-version VERSION --rs-data DATA --rs-parity PARITY --burst BURST`

Sample run

```
[darren@darren_laptop tests]$ blkar calc 1234 --sbx-version 17 --rs-data 10 --rs-parity 2
SBX container general info
========================================
    SBX container version        : 17
    SBX container block size     : 512
    SBX container data  size     : 496

SBX block distribution
========================================
    Metadata    block count      : 3
    Data only   block count      : 10
    Data parity block count      : 2
    Total       block count      : 15

Error correction info
========================================
    RS data   shard count        : 10
    RS parity shard count        : 2
    Burst error resistance level : 0

Error correction parameters interpretation
========================================
    The container can tolerate 2 SBX block corruptions
    in any block set.

    A block set consists of 12 blocks (6144 bytes).

    In total, 2 blocks(1024 bytes) may be corrupted in
    any block set.

File and container size
========================================
    File size                    : 1234
    SBX container size           : 7680
```