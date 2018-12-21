## Can this replace parchive2?
**No**. Parchive2 is much more powerful in capability - the parity files can repair blocks anywhere in the data files rather than just blocks in the same block set. With SBX version 17, 18, 19, if the no. of blocks damaged in a block set is greater than the number of parity blocks, there are no ways to recover from it. Burst error resistance scheme helps alleviate that slightly by decreasing chances of burst errors damaging the entire block set, but still nowhere near what parchive2 is capable of.

## Should I use this or parchive2?
Depends on if you care more about sector level data recovery or error correction. Using SBX versions 17, 18, 19 will give you some level of error correction capability, but still nowhere near what parchive2 can provide (see above). SBX's strength lies in its simplicity (encoding and decoding operations are fast), and is designed with sector level data recovery in mind.

With sufficiently high burst error resistance level, blkar might suffice in the specific scenario you have in mind. But you should plan carefully regardless of the tool you pick.

## I have something really important, what should I use?
Ideally you would use both, as parchive2 does not facilitate sector level data recovery, but the SBX format does. By using parchive2 and any SBX version not RS enabled (versions 1, 2, 3), you get both easy sector level recovery and powerful error correction capability for your file. See [extremely resilient archive](https://github.com/darrenldl/blockyarchive/wiki/Extremely-resilient-archive) for more info on this.

## When should I use versions 17, 18, 19 then?
Personally I added the 3 versions since I wanted a single archive with sector level recovery capability as well as error correction, while keeping the scheme relatively simple. Parchive2 requires storing multiple files (data file + some parity files) which always annoyed me slightly.

Ultimately depends on what error pattern you're expecting on your storage/transfer medium. If it's a network transfer, then par2 is probably better, if it's stored on disk, then you'll have to evaluate what kind of disk damage you want to avoid, if it's a CD/DVD, software specialised in that area (e.g. dvdrescue) are probably better, and so on.