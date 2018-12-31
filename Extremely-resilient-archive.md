There are two main options, one uses blkar exclusively, and one uses blkar + par2

## blkar only
You can ask blkar to use a fairly high burst error resistance level (e.g. 100) to lower probability of burst errors affecting the archive.

Blkar does not limit the burst error resistance level during encoding, but in operations where it needs to determine the burst error resistance level, it only guesses up to (and including) level 1000 automatically.

`decode`, `repair`, and `sort` modes support `--burst` flag which overrides the burst error resistance level and blkar skips guessing if level is provided manually. Use this if blkar fails to guess the level correctly.

## blkar + par2