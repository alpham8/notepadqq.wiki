# How to write an extension with Ruby

### What you'll need
You'll need [Ruby](https://www.ruby-lang.org/) (of course) and [Bundler](http://bundler.io/). We will assume that you have a basic understanding of these two softwares.

### Let's begin
Create a new empty directory for your extension, then run `bundle init` to create a default [Gemfile](http://bundler.io/gemfile.html) in that directory.

We'll develop an extension that will write "Hello World" on the first tab of any window. So:

    $ mkdir hello-world
    $ cd hello-world
    $ bundle init

### Include the communication interface
Notepadqq communicates with the extensions via JSON messages (see [Extensions-Communication-Protocol](Extensions-Communication-Protocol)). You can (and should!) download a communication interface to abstract from this dirty work. For Ruby, you find it here: https://github.com/notepadqq/example-extensions/tree/master/CommunicationInterfaces/Ruby

So, download `communication_interface.rb` and put it within your source folder (in our case, `hello-world/`).

`communication_interface.rb` depends on `json`: edit your Gemfile and add the line `gem "json"`, then run `bundle install`.

### Start to code
Create a new empty text file within your source folder. For our example, let's call it `main.rb`. Now your directory structure should look like this:

    hello-world/
      communication_interface.rb
      Gemfile
      main.rb

It's time to write `main.rb`:

```ruby
require 'bundler/setup'
require 'notepadqq_api'

# Initialize a new API instance
notepadqqApi = NotepadqqApi.new

# Start the event loop
notepadqqApi.runEventLoop do
  
  # Get a reference to the main Notepadqq object
  @nqq = notepadqqApi.notepadqq
  
  # Array of already initialized windows
  @initializedWindows = []

  # As soon as the extension is started, initialize
  # all the opened windows.
  @nqq.on(:currentExtensionStarted) do
    @nqq.windows.each do |window|
      initWindow(window)
    end
  end
  
  # Each time a new window gets opened, initialize it.
  # When Notepadqq is starting and initializing all the extensions,
  # we might not be fast enough to receive this event: this is why
  # we initialize windows on currentExtensionStarted too.
  @nqq.on(:newWindow) do |window|
    initWindow(window)
  end
  
  def initWindow(window)
    # It could happen that we try to initialize this window twice:
    # on @nqq.newWindow and on @nqq.currentExtensionStarted.
    # We avoid it by keeping track of which window we already initialized.
    return if @initializedWindows.include? window
    @initializedWindows.push window
    
    # Print "Hello World!"
    window.currentEditor.setValue("Hello World!")
  end

end
```

Don't forget to require "bundler/setup": it's essential for being able to package the dependencies along with the extension.

### Manifest
We're almost ready: we need a [manifest](Extensions-Manifest) to describe our extension. Create a new text file called `manifest.json`:

    {
      "name": "Hello World",
      "unique_name": "com.nqq-examples.hello-world",
      "author": "notepadqq",
      "version": "1.0.0",
      "description": "Writes Hello World on the first tab of any window.",
      "runtime": "ruby",
      "runtime_version": "2.1",
      "main": "main.rb"
    }

You can already try the extension if you put its folder within `~/.config/Notepadqq/extensions/`.

### Packaging
We want to provide all the necessary dependencies along with our package, so run:

    $ bundle package

This will copy the required gems to `vendor/cache/`.

Then, follow the steps at [Package an Extension](Package-an-extension) to create an archive.