## Purpose
This page discusses scenarios related to retrieval of SBX blocks (i.e. the blocks of the SBX container). Not all scenarios are designed to be realistic, they are designed to illustrate various techniques for you to pick and apply for your specific scenario.

Data repair is discussed in details in another page.

## Do NOT use blkar on failing media directly
If the media is failing, please use proper imaging software to create a clone image first, as described in [General data rescue](https://github.com/darrenldl/blockyarchive/wiki/General-data-rescue) page. Do **NOT** use blkar directly on failing media.

## SBX container stored in file system, file system became corrupted
Since the partition table is intact, we can still rely on the partition names.

Assuming the corrupted file system occupies the partition /dev/sdb2, then we can use the following command for SBX blocks retrieval
```
blkar rescue /dev/sdb2 rescued_data/
```
The retrieved SBX blocks are stored in the `rescued_data` directory.

## SBX container stored in file system, partition table became corrupted or wiped

## SBX container written into disk directly using tools like dd

## SBX container on disk image but off by 7 bytes (not aligned at sector sized blocks)

## SBX container on CD/DVD/Blu-rays (UDF file system)
TODO

## SBX container is certain to be in some range of the image, want to avoid scanning the entire disk

## Interrupting rescue operation

## Only want to check if image has SBX containers by scanning for just one metadata block

## Only want to rescue SBX container of certain uid

## Only want to rescue all metadata blocks just to survey the containers that are stored

## Only want to index all SBX containers by scanning all metadata blocks and output in JSON format