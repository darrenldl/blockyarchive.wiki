## Purpose

This page discusses scenarios related to repair of SBX containers. Not all scenarios are designed to be realistic, they are designed to illustrate various techniques for you to pick and apply for your specific scenario.

## Only want to see if it's repairable

This is often a good idea, since sometimes maybe the damaged portion is of a pattern you recognise or know, and you can fix it manually. To ask blkar to only check if the container is fixable, you can add the --dry-run flag to the command.

```bash
blkar repair --dry-run container.sbx
```

The repairs will only be done in memory, and the statistics are reported as usual, but nothing will be written back to the container
