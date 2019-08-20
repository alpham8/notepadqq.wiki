<p align="center"><img src="https://notepadqq.com/_static/screenshots/macos.png" width="755">

## Compile Instructions

### Dependencies

Notepadqq requires at least version 5.x of `qt`, along with `QtWebEngine` to compile. The easiest way to download and install the required dependencies is through Homebrew:

1. Install [Homebrew](https://brew.sh/) following the instructions on their website, if you do not already have it.
1. Open a terminal and install the dependencies with the `brew` command:
```
brew install qt uchardet pkg-config
```
3. Add qt's executables to your `$PATH`:
```
echo 'export PATH="/usr/local/Cellar/qt/<version>/bin:$PATH"' >> ~/.bash_profile
```
  where you should replace `<version>` with the version of Qt that you just installed, for example "5.11.1".

4. Open a new terminal session so that the system variable change takes effect.
<!--5. Symlink qt's libraries to the appropriate system location so that qmake will be able to find them when you go to compile Notepadqq:
```
brew link --force qt@5.5
```-->

### Compiling Notepadqq
1. Grab the newest source code zip from the [releases](https://github.com/notepadqq/notepadqq/releases) page or clone the git repository for a bleeding edge build.
1. `cd` into the directory in your favourite terminal app
1. Run the `configure` script:
```
./configure
```
The script should find successfully all the required qt libraries and generate a Makefile. If the script says "Not Found" for any of the required libraries, please make sure that you have linked the qt libraries into your `$PATH` through the above described `brew` command.

4. Compile it!
```
make
```
5. Notepadqq should successfully compile, and the compiled `.app` can be found in `notepadqq-x.x.x/out/release/notepadqq.app`. You can copy the `notepadqq.app` file into your Applications directory, and you are all good to go!

## Common issues

### Compiling from command line works fine, but when trying from QtCreator it can't find the dependency uchardet.
Make sure uchardet is installed from brew, then add path `/usr/local/bin` at the end of the PATH environment variable in the project build configuration.


(Authored by [Meissa](https://github.com/Meissa))