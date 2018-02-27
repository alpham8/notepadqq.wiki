![screen shot 2018-02-26 at 18 41 24](https://user-images.githubusercontent.com/10284121/36705940-d58b86e4-1b24-11e8-84c1-4dab99722959.png)

## Compile Instructions

### Dependencies

Notepadqq requires at least version 5.x of `qt`, along with `qt5-qtwebkit` to compile. The easiest way to download and install the required dependencies is through Homebrew:

1. Install [Homebrew](https://brew.sh/) following the instructions on their website, if you do not already have it.
1. Open a terminal and install qt with the `brew` command:
```
brew install qt@5.5
```
3. Add qt's executables to your `$PATH`:
```
echo 'export PATH="/usr/local/opt/qt@5.5/bin:$PATH"' >> ~/.bashrc
```
4. Open a new terminal session so that the system variable change takes effect.
5. Symlink qt's libraries to the appropriate system location so that qmake will be able to find them when you go to compile Notepadqq:
```
brew link --force qt@5.5
```

### Compiling Notepadqq
1. Grab the newest source code zip from the [releases](https://github.com/notepadqq/notepadqq/releases) page or clone the git repository for a bleeding edge build.
1. `cd` into the directory in your favourite terminal app
1. Run the `configure` script:
```
./configure
```
The script should find successfully find all the required qt libraries and generate a Makefile. If the script says "Not Found" for any of the required libraries, please make sure that you have linked the qt libraries into your `$PATH` through the above described `brew` command.

4. Compile it!
```
make
```
5. Notepadqq should successfully compile, and the compiled .app can be found in `notepadqq-x.x.x/out/release/notepadqq.app`. You can copy the `notepadqq.app` file into your Applications directory, and you are all good to go!


(Authored by [Meissa](https://github.com/Meissa))