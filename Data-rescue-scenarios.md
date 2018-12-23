## Purpose
This page discusses scenarios related to retrieval of SBX blocks (i.e. the blocks of the SBX container). Not all scenarios are designed to be realistic, they are designed to illustrate various techniques for you to pick and apply for your specific scenario.

Data repair is discussed in details in another page.

## Do NOT use blkar on failing media directly
If the media is failing, please use proper imaging software to create a clone image first, as described in [General data rescue](https://github.com/darrenldl/blockyarchive/wiki/General-data-rescue) page. Do **NOT** use blkar directly on failing media.

## 1. SBX container stored on common disk file system, file system became corrupted

## 2. SBX container written into disk directly using tools like dd

## 3. SBX container on disk image but off by 7 bytes (not aligned at sector sized blocks)

## 4. SBX container on CD/DVD/Blu-rays (UDF file system)
TODO

## 5. SBX container is certain to be in some range of the image, want to avoid scanning the entire disk

## 6. Interrupting rescue operation

## 7. Only want to check if image has SBX containers by scanning for just one metadata block

## 8. Only want to rescue SBX container of certain uid

## 9. Only want to rescue all metadata blocks just to survey the containers that are stored

## 10. Only want to index all SBX containers by scanning all metadata blocks and output in JSON format