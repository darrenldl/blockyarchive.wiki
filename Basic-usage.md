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

## Repair
Typical command invocation

`blkar repair CONTAINER`

The command will display a warning message about risk of repair mode, as the mode modifies the container in-place. This may damage the container further and prohibit further analysis and repairs. It is best to make a backup copy of the container before trying to repair.

If you only want to see if repairs would be successful, you can supply the `--dry-run` flag, then all repairs will only be done in memory, and the container is not modified.

You may find the verbose flag especially useful in this mode, as it will display all the repairs, and whether the repairs were successful or not.

Sample run
```
[darren@darren_laptop tests]$ blkar repair test.sbx -v
Warning :

    Repair mode modifies the SBX container in-place.

    This may cause further damage to the container and prohibit further
    data recovery if incorrect automatic repairs are made.

    It is advisable to make a copy of the container and work on the copy
    rather than repairing the original container directly.

Do you wish to continue? [y/N] y
Press Ctrl-C to interrupt
Reference block scanning progress
Time elapsed : 00:00:00  Average rate :      2K bytes/s                                               

Using metadata block as reference block, SBX version 17, located at byte 0 (0x0)

Using burst error resistance level 0 for the container

SBX block repairing progress
Replaced invalid metadata block at 512 (0x200) with reference block                                 

Repair failed     for block set [1..=12], failed   block no. : 1 at byte 1536 (0x600)               
2 at byte 2048 (0x800)
3 at byte 2560 (0xA00)
Repair successful for block set [421..=432], repaired block no. : 428 at byte 220160 (0x35C00)      
Repair successful for block set [985..=996], repaired block no. : 990 at byte 507904 (0x7C000)      
Repair successful for block set [1213..=1224], repaired block no. : 1220 at byte 625664 (0x98C00)   
Repair successful for block set [1861..=1872], repaired block no. : 1864 at byte 955392 (0xE9400)   

Time elapsed : 00:00:00  Average rate :     25K blocks/s                                            
SBX version                              : 17
Block size used in checking              : 512
Number of blocks processed               : 2547
Number of blocks passed check (metadata) : 2
Number of blocks passed check (data)     : 2537
Number of blocks failed check            : 8
Number of blocks repaired (metadata)     : 1
Number of blocks repaired (data)         : 4
Number of blocks failed to repair (data) : 3
Time elapsed                             : 00:00:00
Some repairs failed
```

## Show
Typical command invocation

`blkar show CONTAINER`

This handles all 6 versions of SBX blocks.

By default it stops after finding the first metadata block. You can supply the flag `--show-all` to make it go through the entire file.

Sample run
```
[darren@darren_laptop tests]$ blkar show test.sbx 
Press Ctrl-C to interrupt
Metadata block scanning progress
Found at byte          : 0 (0x0)                                                                      

File UID               : 4557A870EFE5
File name              : test
SBX container name     : test.sbx
SBX container version  : 17 (0x11)
RS data shard count    : 10
RS parity shard count  : 2
File size              : 1048576
File modification time : 2018-12-21 10:12:45 (UTC)  2018-12-21 21:12:45 (Local)
SBX encoding time      : 2018-12-21 10:19:18 (UTC)  2018-12-21 21:19:18 (Local)
Hash                   : SHA256 - 3b79b53919149d98e6f9325a143a6cb975d29d608930b348d8ca6814bd0e05d7
Time elapsed : 00:00:00  Average rate :      2K bytes/s          
```

## Rescue
Typical command run

`blkar rescue DISK_IMAGE RESCUE_DIR LOGFILE`

LOGFILE allows you to resume your progress similar.

Rescue mode is similar to ddrescue in usage, but rsbx only scans linearly and does not have algorithms for extracting as much data as possible from a failing disk. If you have a failing drive, **DO NOT** use rsbx directly on the failing disk, use proper imaging software.

Rescue mode extracts all versions of SBX blocks and store them as `RESCUE_DIR/UID` where the UID is the file uid of the SBX container.

Sample run
```
[darren@darren_laptop tests]$ blkar rescue disk.img rescued_data rescue.log
Press Ctrl-C to interrupt
Data rescue progress
Time elapsed : 00:00:00  Average rate :  13.55M bytes/s                                               
Number of bytes processed             : 1355264
Number of blocks processed            : 2544
Number of blocks processed (metadata) : 3
Number of blocks processed (data)     : 2541
```
Rescued data
```
[darren@darren_laptop tests]$ ls rescued_data/
4557A870EFE5
```
Log file content
```
[darren@darren_laptop tests]$ cat rescue.log 
bytes_processed=1355264
blocks_processed=2544
meta_blocks_processed=3
data_blocks_processed=2541
```