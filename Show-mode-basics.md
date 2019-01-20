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