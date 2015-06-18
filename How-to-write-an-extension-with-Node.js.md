# How to write an extension with Node.js

**WARNING: THIS IS AN ALPHA FEATURE. YOU WON'T FIND IT IN THE NOTEPADQQ MASTER BRANCH.**

### What you'll need
You'll need [Node.js](https://www.ruby-lang.org/) (of course). Notepadqq supports Node 0.12. We will assume that you have a basic understanding of this platform.

### Let's begin
Create a new empty directory for your extension. We need two special files inside this directory: `nqq-manifest.json` and `package.json`. 

`nqq-manifest.json` contains information about your extension for Notepadqq:
```json
{
  "name": "Hello World",
  "unique_name": "com.example.my-hello-world",
  "author": "notepadqq",
  "version": "1.0.0",
  "description": "My first extension",
  "runtime": "nodejs",
  "main": "main.js"
}
```

The other file, `package.json`, is a basic package file for Node that specifies our dependencies:
```json
{
  "name": "hello-world",
  "version": "1.0.0",
  "dependencies": { },
  "private": true
}
```

### Include the Notepadqq APIs
Notepadqq communicates with the extensions via JSON messages (see [Extensions-Communication-Protocol](Extensions-Communication-Protocol)). You can (and should!) download a library to abstract from this dirty work. For Node, you find it here: https://www.npmjs.com/package/notepadqq-api

So, install notepadqq-api by running the following command from your extension directory:

    npm install notepadqq-api --save

This will automatically update your `package.json`.

### Start to code
Create a new empty text file within your source folder. For our example, let's call it `main.js` as specified in `nqq-manifest.json`. Now your directory structure should look like this:

    hello-world/
      main.js
      node_modules/
      nqq-manifest.json
      package.json

It's time to write `main.js`:

```javascript
require 'bundler/setup'
require 'notepadqq_api'

# Initialize a new API instance
@api = NotepadqqApi.new

# Start the event loop
@api.run_event_loop do
  
  # Get a reference to the main Notepadqq object
  @nqq = @api.notepadqq

  # Print something as soon as the extension starts
  @nqq.on(:currentExtensionStarted) do
    puts "Started"
  end
  
  # Each time a new window gets opened, initialize it.
  @api.on_window_created do |window|
    window.currentEditor.setValue("Hello World!")
  end

end
```

### Packaging
We want to provide all the necessary dependencies along with our package, so run:

    $ bundle package --all-platforms

This will copy the required gems to `vendor/cache/`.

Then, follow the steps at [Package an Extension](Package-an-extension) to create an archive.