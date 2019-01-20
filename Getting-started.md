## Notes
Since blkar is designed to be very self-contained for user to carry around easily, there are a lot of built in facilities like help messages, `calc` mode, and `encode` mode with `--info-only` flag, which should satisfy your need most of the time.

You should be able to find most of the usage info mentioned in this document in the help messages as well.

If you need to do more than info lookup, and need to know the exact behaviour of rsbx in different scenarios, consult the [blkar specification](https://github.com/darrenldl/blockyarchive/blob/master/BLKAR_SPECS.md).

The specification is reviewed and updated on a best effort basis periodically. This means the specs is normally very accurate as blkar's code base does not(and should not) change much. If you need to rely on the specs for critical purposes, feel free to open an issue to request a specs review.

## General behaviour
All behaviours of blkar are designed to be as reasonable as possible, and all modes support graceful handling of Ctrl-C.

## Common features across all modes
All modes support JSON output mode. You can invoke this by supplying the `--json` flag.

## Creating SBX container
First step is to encode your file. `blkar encode foo` will encode the file `foo` and produce `foo.sbx`. blkar defaults to using SBX version 1, which uses block size of 512 bytes and does not have error correction enabled.

The default SBX version is usually okay, allow you to rescue data in most data fragmentation scenarios.

See [Basic usage guide](https://github.com/darrenldl/rust-SeqBox/wiki/Basic-usage) for an overview of differences between the different versions.

`blkar encode --help` also gives you a table of the features provided by the different versions.

## Decoding the SBX container
When you want to retrieve the original file from the container, just do `blkar decode foo.sbx`. The `.sbx` extension is completely optional.

If hash is previously recorded during the encoding process, blkar will hash the output file automatically to verify the integrity of the file.

Note that decode mode does not repair any data. To repair the container, repair mode will need to be invoked (see below).

## Viewing the SBX container
`blkar show foo.sbx` will find the first metadata block and display all valid metadata fields recorded.

Alternatively use `blkar show --show-all foo.sbx` to find and show all metadata blocks.

## Maintenance
The check and repair modes are the most useful modes for maintenance of the container.

`blkar check foo.sbx` only checks for validity of the individual SBX blocks in the containers, and does not take any error correction schemes into account.

`blkar repair foo.sbx` tries to repair the container if error correction is enabled for the version, and exits otherwise.

## Data rescue
If you have any experience with data recovery using Linux, chances are you have used `ddrescue` before to image failing disks before. Rescue mode in blkar is similar in usage, but specialised to rescue SBX blocks only.

Note that you should still use `ddrescue` first for a failing drive instead of rsbx, see [Data rescue guide](https://github.com/darrenldl/rust-SeqBox/wiki/Data-rescue) for important steps on how to rescue your SBX containers from failing devices.

The [Basic usage guide](https://github.com/darrenldl/rust-SeqBox/wiki/Basic-usage) contains more info on rescue mode, and also what steps you may need to do before repairing your container.