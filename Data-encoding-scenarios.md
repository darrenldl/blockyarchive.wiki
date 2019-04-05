## Purpose

This page discuss scenarios related to encoding of data. Not all scenarios are designed to be realistic, they are designed to illustrate various techniques for you to pick and apply for your specific scenario

## Encoding a single file with no forward error correction

Sometimes the file itself already has forward error correction, or you just want a very quick encoding for temporary storage/transfer where you can tolerate slight losses, but sector level recoverability is still desirable

Blkar by default uses forward error correction (FEC) during encoding, so you'll need to pick one of the SBX versions which does not have FEC enabled.

Suppose the file is called `something.png`, then we can do the following for example

```
blkar encode --sbx-version 1 something.png
```

This uses SBX version 1, the default hashing algorithm (SHA256), and outputs to `something.png.sbx`. If blkar detects `something.png.sbx` exists already, it will prompt you and terminate. If you wish to overwrite the destination file, you can supply the `-f` (or `--force`) flag.

## Encoding multiple files by encoding data from stdin

blkar cannot archive multiple files together, so you'll need to use things like tar to bundle files together first

However, blkar encode mode supports receiving input from stdin since 2.1.0, so you can do this in one go easily

```bash
tar cvf - something | blkar encode - container.sbx
```

the `-` on blkar side asks blkar to take input from stdin instead of file

## Want to double check parameters and final container size
