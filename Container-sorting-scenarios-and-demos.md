## Purpose

This page discusses scenarios related to sorting SBX containers. Not all scenarios are designed to be realistic, they are designed to illustrate various techniques for you to pick and apply for your specific scenario.

## You want to adjust the burst error resistance level

[Demo](https://asciinema.org/a/yV5bpXKrhpnmz3NSlQDgAaicC)

You can supply `--burst` flag to specify the burst error resistance level to use for the sorted container.

## You only want to check if the container blocks are in the correct order

You can supply `--dry-run` flag to sort mode and it'll only report the statistics without writing to any files.

## You want to merge multiple corrupted copies to get a good copy
