## Basic show

[Demo](https://asciinema.org/a/B1SOBl4isC24FPRgF8hpArhTk)

## See what SBX containers disk or disk image contains, if any

[Demo](https://asciinema.org/a/PGoomOEjhErjg2yPl5xkGrgSL)

You can simply do

```
blkar show --show-all disk.img
```

The demo uses a disk image, but the operations are the same for an actual disk (replace `disk.img` with `/dev/sda` etc).

Note that show mode is restricted to metadata blocks, if you created your SBX container using without metadat blocks (i.e. via `--no-meta` flag), then your container will not be displayed here.
