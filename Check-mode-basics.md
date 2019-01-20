## Notes
Since blkar is designed to be very self-contained for user to carry around easily, there are a lot of built in facilities like help messages, `calc` mode, and `encode` mode with `--info-only` flag, which should satisfy your need most of the time.

You should be able to find most of the usage info mentioned in this document in the help messages as well.

If you need to do more than info lookup, and need to know the exact behaviour of rsbx in different scenarios, consult the [blkar specification](https://github.com/darrenldl/blockyarchive/blob/master/BLKAR_SPECS.md).

The specification is reviewed and updated on a best effort basis periodically. This means the specs is normally very accurate as blkar's code base does not(and should not) change much. If you need to rely on the specs for critical purposes, feel free to open an issue to request a specs review.

## General behaviour
All behaviours of blkar are designed to be as reasonable as possible, and all modes support graceful handling of Ctrl-C.

## Common features across all modes
All modes support JSON output mode. You can invoke this by supplying the `--json` flag.

## Check
Typical command invocation

`blkar check CONTAINER`

You may find the verbose flag especially useful in this mode, as it will display the exact locations of the blocks that failed the check.

Sample run with verbose flag
```
[darren@darren_laptop tests]$ blkar check test.sbx -v
Press Ctrl-C to interrupt
Reference block scanning progress
Time elapsed : 00:00:00  Average rate :      2K bytes/s

Using metadata block as reference block, SBX version 17, located at byte 0 (0x0)

SBX block checking progress
Block failed check, version : 17, block size : 512, at byte 512 (0x200)
Block failed check, version : 17, block size : 512, at byte 1536 (0x600)
Block failed check, version : 17, block size : 512, at byte 2048 (0x800)
Block failed check, version : 17, block size : 512, at byte 2560 (0xA00)
Block failed check, version : 17, block size : 512, at byte 220160 (0x35C00)
Block failed check, version : 17, block size : 512, at byte 507904 (0x7C000)
Block failed check, version : 17, block size : 512, at byte 625664 (0x98C00)
Block failed check, version : 17, block size : 512, at byte 955392 (0xE9400)

Time elapsed : 00:00:00  Average rate :     25K bytes/s
SBX version                              : 17
Block size used in checking              : 512
Number of blocks processed               : 2547
Number of blocks passed check (metadata) : 2
Number of blocks passed check (data)     : 2537
Number of blocks failed check            : 8
Time elapsed                             : 00:00:00
```