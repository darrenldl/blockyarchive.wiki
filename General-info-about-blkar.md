## Notes
Since blkar is designed to be very self-contained for user to carry around easily, there are a lot of built in facilities like help messages, `calc` mode, and `encode` mode with `--info-only` flag, which should satisfy your need most of the time.

You should be able to find most of the usage info mentioned in this document in the help messages as well.

If you need to do more than info lookup, and need to know the exact behaviour of rsbx in different scenarios, consult the [blkar specification](https://github.com/darrenldl/blockyarchive/blob/master/BLKAR_SPECS.md).

The specification is reviewed and updated on a best effort basis periodically. This means the specs is normally very accurate as blkar's code base does not(and should not) change much. If you need to rely on the specs for critical purposes, feel free to open an issue to request a specs review.

## General behaviour
All behaviours of blkar are designed to be as reasonable as possible, and all modes support graceful handling of Ctrl-C.

## Common features across all modes
All modes support JSON output mode. You can invoke this by supplying the `--json` flag.