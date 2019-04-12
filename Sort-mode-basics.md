Typical command invocation

`blkar sort CONTAINER`

The sorted container is stored as `CONTAINER.sorted` by default.

blkar does not support in-place sorting as it severely complicates the sorting logic when block set interleaving pattern is taken into account.

Sort mode is mainly designed for

- Fixing the ordering of SBX blocks so repair mode can process the container

- Adjusting the burst error resistance level of an existing container

  - By default blkar guesses the original burst error resistance level and uses that for the output container, but you can specify a new one using `--burst` option

Sort mode addtionally supports multi-pass output. By specifying `--multi-pass` or `--multi-pass-no-skip`, truncation on output container is disabled. This means the output container is not reset to zero size when writing, and blkar can accumulate progress over multiple runs.

This functionality is inspired by [lzip](https://www.nongnu.org/lzip/)'s capability of merging damaged copies of archives to form a good one.

**Sample run for merging**

Say we have `foo0.sbx`, `foo1.sbx`, `foo2.sbx` which all have varying degrees of damage upon checking with check mode, and repair mode dry run tells you they cannot be repaired successfully. Now you want to merge all of the good blocks together and see if that fixes it or allows repair mode to do something at least. You can do the following

```bash
$ blkar sort foo0.sbx out.sbx --multi-pass
$ blkar sort foo1.sbx out.sbx --multi-pass
$ blkar sort foo2.sbx out.sbx --multi-pass
```

then check and/or repair as you see fit

```bash
$ blkar check out.sbx
$ blkar repair out.sbx
```
