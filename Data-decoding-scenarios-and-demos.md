## Purpose

This page discusses scenarios related to decoding SBX containers. Not all scenarios are designed to be realistic, they are designed to illustrate various techniques for you to pick and apply for your specific scenario.

## You have multiple partially good versions of SBX containers, but you don't want to merge using sort mode prior to getting a good output

Sort mode supports `--multi-pass` for updating the final container across multiple runs, this essentially allows you to "merge" several partially good containers together.

But you don't want to do that first. Don't worry, decode mode has something similar.
