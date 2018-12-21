## Notes
Since blkar is designed to be very self-contained for user to carry around easily, there are a lot of built in facilities like help messages, `calc` mode, and `encode` mode with `--info-only` flag, which should satisfy your need most of the time.

You should be able to find most of the usage info mentioned in this document in the help messages as well.

If you need to do more than info lookup, and need to know the exact behaviour of rsbx in different scenarios, consult the [blkar specification](https://github.com/darrenldl/blockyarchive/blob/master/BLKAR_SPECS.md).

The specification is reviewed and updated on a best effort basis periodically. This means the specs is normally very accurate as blkar's code base does not(and should not) change much. If you need to rely on the specs for critical purposes, feel free to open an issue to request a specs review.

## General behaviour
All behaviours of blkar are designed to be as reasonable as possible, and all modes support graceful handling of Ctrl-C.

## Encode
Encode command with most options used

`blkar encode INFILE OUT --sbx-version VERSION --hash-type HASH --rs-data DATA --rs-parity PARITY --burst BURST`

DATA, PARITY, BURST are ignored if the VERSION is not one of 17, 18, 19.

#### Output file path determination
blkar attempts to do smart output file name computation, the full decision tree of how the final output path is calculated is shown below
- if OUT does not exist
  - OUT is used directly
- else
  - if OUT is a directory
    - final output path will be OUT/INFILE.sbx
  - else
    - OUT is used directly

#### Error correction configuration
In error correction enabled versions(17, 18, 19), $DATA SBX data blocks are followed by $PARITY SBX parity blocks, this forms a single block set. For every block set, you can lose up to $PARITY blocks. Metadata blocks are also duplicated $PARITY times as well.

Invoke blkar calc mode(see below) for a more thorough explanation of a certain configuration, or see [here](https://github.com/darrenldl/blockyarchive/blob/master/SBX_FORMAT.md#for-versions--170x11-180x12-190x13) for more details on the container format.

$BURST indicates the burst error resistance level. It essentially means the container can tolerate $PARITY burst errors in every block set, and each burst error may be up to $BURST SBX blocks. See [here](https://github.com/darrenldl/blockyarchive/blob/master/SBX_FORMAT.md#block-set-interleaving-scheme) for more details on how block sets are interleaved to achieve this.

#### Tables and lists
Table of features of the different features. The table can also be seen by invoking `rsbx encode --help`.

|                    | SBX block size | Reed-Solomon | Burst error resistance |
| ---                | ---            | ---          | ---                    |
| (default)  1       |      512 bytes |  not enabled |          not supported |
|           2        |      128 bytes |  not enabled |          not supported |
|           3        |     4096 bytes |  not enabled |          not supported |
|          17 (0x11) |      512 bytes |      enabled |              supported |
|          18 (0x12) |      128 bytes |      enabled |              supported |
|          19 (0x13) |     4096 bytes |      enabled |              supported |

List of hash algorithms supported : `sha1`, `sha256(default)`, `sha512`, `blake2b-512`.

The list can also be seen by invoking `blkar encode --help`.

#### Basic data calculation
Invoking encode mode with the flag `--info-only` will invoke a dry run - blkar displays some information regarding the output container then exit.

Sample output
```
[darren@darren_laptop tests]$ blkar encode test --info-only
File name                : test
SBX container name       : test.sbx
SBX container version    : 1
SBX container block size : 512
SBX container data  size : 496
File size                : 1048576
SBX container size       : 1083392
File modification time   : 2018-12-21 10:12:45 (UTC)  2018-12-21 21:12:45 (Local)
```

The information is not very detailed by design, if you need more information, see calc mode below.

## Decode
Typical invocation

`blkar decode CONTAINER OUT`

#### Output file path determination
- if OUT is not provided
  - the file name stored(if present) in the SBX container is used
- else
  - if OUT is a directory
    - final output path will be OUT/STORED_NAME
  - else
    - OUT is used directly

Data is not repaired in this mode, you will need to invoke repair mode (see below) in order to repair should the decoding fail.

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

## Check
Typical command invocation

`blkar check CONTAINER`

You may find the verbose flag especially useful in this mode, as it will display the exact locations of the blocks that failed the check.

Sample run with verbose flag
```
[darren@darren_laptop tests]$ blkar check test.sbx -v
Press Ctrl-C to interrupt
Reference block scanning progress
Time elapsed : 00:00:00  Average rate :      3K bytes/s                                               

Using metadata block as reference block, SBX version 17, located at byte 512 (0x200)

SBX block checking progress
Block failed check, version : 17, block size : 512, at byte 0 (0x0)                                
Block failed check, version : 17, block size : 512, at byte 211968 (0x33C00)                       
Block failed check, version : 17, block size : 512, at byte 376832 (0x5C000)                       
Block failed check, version : 17, block size : 512, at byte 829952 (0xCAA00)                       
                                                                                                   
Time elapsed : 00:00:00  Average rate :     25K bytes/s                                            
SBX version                              : 17
Block size used in checking              : 512
Number of blocks processed               : 2547
Number of blocks passed check (metadata) : 2
Number of blocks passed check (data)     : 2541
Number of blocks failed check            : 4
Time elapsed                             : 00:00:00
```

## Repair
Typical command invocation

`rsbx repair CONTAINER`

The command will display a warning message about risk of repair mode, as the mode modifies the container in-place. This may damage the container further and prohibit further analysis and repairs. It is best to make a backup copy of the container before trying to repair.

If you only want to see if repairs would be successful, you can supply the `--dry-run` flag, then all repairs will only be done in memory, and the container is not modified.

You may find the verbose flag especially useful in this mode, as it will display all the repairs, and whether the repairs were successful or not.

Sample run
```
[darren@darren_laptop tests]$ rsbx repair test.sbx -v
Warning :

   Repair mode modifies the SBX container in-place.

   This may cause further damage to the container and prohibit further
   data recovery if incorrect automatic repairs are made.

   It is advisable to make a copy of the container and work on the copy
   rather than repairing the original container directly.

Do you wish to continue? [y/N] y
Press Ctrl-C to interrupt
Reference block scanning progress
Time elapsed : 00:00:00  Average rate :      3K bytes/s

Using metadata block as reference block, located at byte 512 (0x200)

Using burst error resistance level 0 for output container

SBX block repairing progress
Repair successful for block set [6421..=6432], repaired block no. : 6427 at byte 3291648 (0x323A00)
6428 at byte 3292160 (0x323C00)
Repair failed     for block set [10945..=10956], failed   block no. : 10951 at byte 5607936 (0x559200)
10953 at byte 5608960 (0x559600)
10955 at byte 5609984 (0x559A00)
Repair failed     for block set [14521..=14532], failed   block no. : 14522 at byte 7436288 (0x717800)
14523 at byte 7436800 (0x717A00)
14524 at byte 7437312 (0x717C00)

Time elapsed : 00:00:00  Average rate :    223K blocks/s
SBX version                              : 17
Block size used in checking              : 512
Number of blocks processed               : 25383
Number of blocks processed (metadata)    : 2
Number of blocks processed (data)        : 25372
Number of blocks failed to process       : 9
Number of blocks repaired (metadata)     : 1
Number of blocks repaired (data)         : 2
Number of blocks failed to repair (data) : 6
Time elapsed                             : 00:00:00
Some repairs failed
```

## Show
Typical command invocation

`rsbx show CONTAINER`

This handles all 6 versions of SBX blocks.

By default it stops after finding the first metadata block. You can supply the flag `--show-all` to make it go through the entire file.

Sample run
```
[darren@darren_laptop tests]$ rsbx show test.sbx
Press Ctrl-C to interrupt
Metadata block scanning progress
Found at byte          : 0 (0x0)

File UID               : CC3181EA0FD5
File name              : test
SBX container name     : test.sbx
SBX container version  : 17 (0x11)
RS data shard count    : 10
RS parity shard count  : 2
File size              : 10485760
File modification time : 2018-03-22 14:05:21 (UTC)  2018-03-23 01:05:21 (Local)
SBX encoding time      : 2018-03-22 14:05:38 (UTC)  2018-03-23 01:05:38 (Local)
Hash                   : SHA256 - e5b844cc57f57094ea4585e235f36c78c1cd222262bb89d53c94dcb4d6b3e55d
Time elapsed : 00:00:00  Average rate :      2K bytes/s
```

## Rescue
Typical command run

`rsbx rescue DISK_IMAGE RESCUE_DIR LOGFILE`

LOGFILE allows you to resume your progress similar.

Rescue mode is similar to ddrescue in usage, but rsbx only scans linearly and does not have algorithms for extracting as much data as possible from a failing disk. If you have a failing drive, **DO NOT** use rsbx directly on the failing disk, use proper imaging software.

Rescue mode extracts all versions of SBX blocks and store them as `RESCUE_DIR/UID` where the UID is the file uid of the SBX container.

Sample run
```
[darren@darren_laptop tests]$ rsbx rescue disk.img rescue_dir log
Press Ctrl-C to interrupt
Data rescue progress
Time elapsed : 00:00:00  Average rate :  38.20M bytes/s                                     
Number of bytes processed             : 12996096
Number of blocks processed            : 25377
Number of blocks processed (metadata) : 3
Number of blocks processed (data)     : 25374
```
Rescued data
```
[darren@darren_laptop tests]$ ls rescue_dir/
CC3181EA0FD5
```
Log file content
```
[darren@darren_laptop tests]$ cat log 
bytes_processed=12996096
blocks_processed=25377
meta_blocks_processed=3
data_blocks_processed=25374
```