# Package an extension

Before you can load the extension in Notepadqq, you have to package it.

### Manifest
Create a [manifest](Extensions-Manifest)!

### Prepare the package
#### Ruby
You have to use Bundler to copy the extension dependencies to `vendor/cache`: run

    $ bundle package --all-platforms

When creating the compressed package in the next step, you **must not** include the `vendor/bundle` directory. 

### Create the package
Compress your files in a tar.gz archive. Be careful: the `manifest.json` file should go in the top-level directory of the archive, not in a subdirectory. Then, change the archive extension from `*.tar.gz` to `*.nqqext`.