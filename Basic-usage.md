## Notes
Since rsbx is designed to be very self-contained for user to carry around easily, there are a lot of built in facilities like help messages, `calc` mode, and `encode` mode with `--info-only` flag, which should satisfy your need most of the time.

You should be able to find most of the usage info mentioned in this document in the help messages as well.

If you need to do more than info lookup, and need to know the exact behaviour of rsbx in different scenarios, consult the [rsbx specification](https://github.com/darrenldl/rust-SeqBox/blob/master/RSBX_SPECS.md).

The specification is reviewed and updated on a best effort basis periodically. This means the specs is normally very accurate as rsbx's code base does not(and should not) change much. If you need to rely on the specs for critical purposes, feel free to open an issue to request a specs review.

## Encode
Encode command with most options shown
```
rsbx encode INFILE OUT --sbx-version VERSION --hash-type HASH --rs-data DATA --rs-parity PARITY --burst BURST
```
DATA, PARITY, BURST are ignored if the VERSION is not one of 17, 18, 19.

#### Output file path determination
rsbx attempts to do smart output file name computation, the full decision tree of how the final output path is calculated is shown below
- if OUT does not exist
  - OUT is used directly
- else
  - if OUT is a directory
    - final output path will be OUT/INFILE.sbx
  - else
    - OUT is used directly

#### Error correction configuration
In error correction enabled versions(17, 18, 19), $DATA SBX data blocks are followed by $PARITY SBX parity blocks, this forms a single block set. For every block set, you can lose up to $PARITY blocks. Metadata blocks are also duplicated $PARITY times as well.

Invoke rsbx calc mode(see below) for a more thorough explanation of a certain configuration, or see [here](https://github.com/darrenldl/rust-SeqBox/blob/master/SBX_FORMAT.md#for-versions--170x11-180x12-190x13) for more details on the container format.

$BURST indicates the burst error resistance level. It essentially means the container can tolerate $PARITY burst errors in every block set, and each burst error may be up to $BURST SBX blocks. See [here](https://github.com/darrenldl/rust-SeqBox/blob/master/SBX_FORMAT.md#block-set-interleaving-scheme) for more details on how block sets are interleaved to achieve this.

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

The list can also be seen by invoking `rsbx encode --help`.

## Decode
## Calc
## Check
## Repair
## Show
## Rescue