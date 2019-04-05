## Purpose

This page only gives you the general instruction and direction. If you are interested in examples of specific scenarios and potential solutions, see the Data rescue scenarios page.

## Data retrieval

### If your drive is failing

**DO NOT** use blkar directly to try to read data from a failing drive.

`ddrescue` is capable of doing smart reads of drives in order to retrieve as much data as possible before the drive fails completely. blkar only does a naive linear scan of the file, and may cause the drive to die much earlier compared to using ddrescue.

Use `ddrescue` or equivalent software to image your disk first, then use blkar to work on the image file with rescue mode.

## Sorting data

Data rescued by rescue mode are valid SBX containers, but the blocks may not be in the original order.

You can fix this by sort mode, this will write out a sorted container using blocks of the input container.

## Repairing data

If your container uses an error correction capable SBX version, then you can invoke the repair mode to try to repair the container. You will need to sort the container prior to repairing.
