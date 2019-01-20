## Purpose
This page discuss scenarios related to encoding of data. Not all scenarios are designed to be realistic, they are designed to illustrate various techniques for you to pick and apply for your specific scenario.

## Encoding a single file with no forward error correction
Sometimes the file itself already has forward error correction, or you just want a very quick encoding for temporary storage/transfer where you can tolerate slight losses, but sector level recoverability is still desirable.

Blkar by default does not enable forward error correction (FEC) during encoding, so the invocation is simple.

Suppose the file is called `something.png`, then we can do the following
```
blkar encode something.png
```

This uses the defaults, specifically it uses SBX version 1, SHA256 hashing algorithm, and outputs to `something.png.sbx`. If blkar detects `something.png.sbx` exists already, it will prompt you and terminate. If you wish to overwrite the destination file, you can supply the `-f` (or `--force`) flag.

## Encoding multiple files

## Encoding data from stdin

## 