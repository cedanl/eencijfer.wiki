The immediate goal is to bring an additional functionality to the `eencijfer` package.

Where users can now run each function manually, it would be neat to do so automatically with a single command.

Therefore an additional command `run-pipeline` is to be implemented, which will run `init`, `convert` and `create-assets`.

In order for this to work, we need to add numerous conditional statements to ensure the pipeline does not fail when certain decoding files are missing.

We can roughly divide the work in the following "stories"

1. Ensure `create_assets` can run even when not all decoding files are present
2. Add conditional flag that lets user add a students-file
3. create `run-pipeline` which lets user run everything at once 
