# How to write an extension with Ruby

**WARNING: THIS IS AN ALPHA FEATURE. YOU WON'T FIND IT IN THE NOTEPADQQ MASTER BRANCH.**

### What you'll need
You'll need [Ruby](https://www.ruby-lang.org/) (of course) and [Bundler](http://bundler.io/). We will assume that you have a basic understanding of these two softwares.

### Let's begin
Create a new empty directory for your extension, then run `bundle init` to create a default [Gemfile](http://bundler.io/gemfile.html) in that directory.

We'll develop an extension that will write "Hello World" on the first tab of any window. So:

    $ mkdir hello-world
    $ cd hello-world
    $ bundle init

### Include the Notepadqq APIs
Notepadqq communicates with the extensions via JSON messages (see [Extensions-Communication-Protocol](Extensions-Communication-Protocol)). You can (and should!) download a library to abstract from this dirty work. For Ruby, you find it here: https://rubygems.org/gems/notepadqq_api

So, add notepadqq_api to your Gemfile specifying the version you want to use. For example:

    gem 'notepadqq_api', '~> x.y.z'

Finally, install the gem by running `bundle install`.

### Start to code
Create a new empty text file within your source folder. For our example, let's call it `main.rb`. Now your directory structure should look like this:

    hello-world/
      Gemfile
      main.rb

It's time to write `main.rb`:

```ruby
require 'bundler/setup'
require 'notepadqq_api'

# Initialize a new API instance
@notepadqqApi = NotepadqqApi.new

# Start the event loop
@notepadqqApi.run_event_loop do
  
  # Get a reference to the main Notepadqq object
  @nqq = @notepadqqApi.notepadqq

  # Print something as soon as the extension starts
  @nqq.on(:currentExtensionStarted) do
    puts "Started"
  end
  
  # Each time a new window gets opened, initialize it.
  @notepadqqApi.on_window_created do |window|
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

    $ bundle package --all-platforms

This will copy the required gems to `vendor/cache/`.

Then, follow the steps at [Package an Extension](Package-an-extension) to create an archive.