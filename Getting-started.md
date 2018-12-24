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