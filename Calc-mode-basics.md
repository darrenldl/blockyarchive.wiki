## Notes
Since blkar is designed to be very self-contained for user to carry around easily, there are a lot of built in facilities like help messages, `calc` mode, and `encode` mode with `--info-only` flag, which should satisfy your need most of the time.

You should be able to find most of the usage info mentioned in this document in the help messages as well.

If you need to do more than info lookup, and need to know the exact behaviour of rsbx in different scenarios, consult the [blkar specification](https://github.com/darrenldl/blockyarchive/blob/master/BLKAR_SPECS.md).

The specification is reviewed and updated on a best effort basis periodically. This means the specs is normally very accurate as blkar's code base does not(and should not) change much. If you need to rely on the specs for critical purposes, feel free to open an issue to request a specs review.

## General behaviour
All behaviours of blkar are designed to be as reasonable as possible, and all modes support graceful handling of Ctrl-C.

## Common features across all modes
All modes support JSON output mode. You can invoke this by supplying the `--json` flag.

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