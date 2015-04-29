# How to write an extension in Ruby

### What you'll need
You'll need [Ruby](https://www.ruby-lang.org/) (of course) and [Bundler](http://bundler.io/). We will assume that you have a basic understanding of these two softwares.

### Let's begin
Create a new empty directory for your extension, then run `bundle init` to create a default [Gemfile](http://bundler.io/gemfile.html) in that directory.

We'll develop an extension that will write "Hello World" on the first tab of any window. So:

    $ mkdir hello-world
    $ cd hello-world
    $ bundle init

### Include the communication interface
Notepadqq communicates with the extensions via JSON messages (see [Extensions-Communication-Protocol](Extensions-Communication-Protocol)). You can (and should!) download a communication interface to abstract from this hard work. For Ruby, you find it here: https://github.com/notepadqq/example-extensions/tree/master/CommunicationInterfaces/Ruby

So, download `communication_interface.rb` and put it within your source folder (in our case, `hello-world/`).

`communication_interface.rb` depends on `json`: edit your Gemfile and add the line `gem "json"`.

### Start to code
Create a new empty text file within your source folder. For our example, let's call it `main.rb`. Now your directory structure should look like this:

    hello-world/
      communication_interface.rb
      Gemfile
      main.rb