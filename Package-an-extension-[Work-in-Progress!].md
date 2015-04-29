# Package an extension

Before you can load the extension in Notepadqq, you have to package it.

### Manifest

Add a `manifest.json` file to the main directory of your extension. For example:

    {
      "name": "GUID Generator",
      "unique_name": "com.notepadqq.guid-generator",
      "author": "notepadqq",
      "version": "1.0.0",
      "description": "A simple GUID generator",
      "runtime": "ruby",
      "runtime_version": "2.1",
      "main": "main.rb"
    }

* **name** the user readable name of the extension.
* **unique_name** a unique name for the extension. This field should *never* change for all the lifetime of the extension, even if name or author get changed. Use a reverse domain name notation, for example "com.yourname.extname".
* **author** is the author of the extension.
* **version** is the version of the extension.
* **description** is a description of the extension.
* **runtime** is used to let Notepadqq know how to handle the extension. For now, the only supported runtime is `ruby`.
* **runtime_version** is the version of the runtime that should be used to run the extension. It's not always significant.
* **main** is a file name that represents the entry point of the extension.

### Prepare the package
#### Ruby
You have to use bundler to copy the extension dependencies to vendor/cache: run `bundle package`.
When creating the compressed package in the next step, you *must not* include the vendor/bundle directory. 

### Create the package
Compress your files in a tar.gz archive. Be careful: the `manifest.json` file should go in the top-level directory of the archive, not in a subdirectory. Then, change the archive extension to `*.nqqext`.