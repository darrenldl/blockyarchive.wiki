## First step
#### If your drive is failing
Do **not** use rsbx directly to try to read data from a failing drive.

`ddrescue` is capable of doing smart reads of drives in order to retrieve as much data as possible before the drive fails completely. rsbx only does a naive linear scan of the file, and may cause the drive to die much earlier compared to using ddrescue.

Use `ddrescue` or equivalent software to image your disk first, then use rsbx to work on the image file with rescue mode.