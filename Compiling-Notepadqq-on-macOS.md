> **Source:** This page is based on [Compiling Notepadqq on macOS](https://github.com/notepadqq/notepadqq/wiki/Compiling-Notepadqq-on-macOS)
> in the wiki of the original Notepadqq project, originally authored by [Meissa](https://github.com/Meissa), and
> updated for this fork: Notepadqq now builds with CMake instead of `./configure` and `make`.

<p align="center"><img src="https://notepadqq.com/_static/screenshots/macos.png" width="755">

Ready-made disk images for Apple silicon are on the [releases page](https://github.com/alpham8/notepadqq/releases).

## Compile Instructions

### Dependencies

Notepadqq requires Qt 6 with QtWebEngine. The easiest way to install the dependencies is through Homebrew:

1. Install [Homebrew](https://brew.sh/) following the instructions on their website, if you do not already have it.
1. Open a terminal and install the dependencies with the `brew` command:
```
brew install cmake ninja qt@6 uchardet editorconfig hunspell
```
3. Let CMake and pkg-config find them, in the terminal you build in:
```
export PATH="$(brew --prefix qt@6)/bin:$PATH"
export CMAKE_PREFIX_PATH="$(brew --prefix qt@6)"
export PKG_CONFIG_PATH="$(brew --prefix uchardet)/lib/pkgconfig:$(brew --prefix editorconfig)/lib/pkgconfig:$(brew --prefix hunspell)/lib/pkgconfig"
```

### Compiling Notepadqq
1. Clone the git repository with its submodules:
```
git clone --recursive https://github.com/alpham8/notepadqq.git
cd notepadqq
```
2. Configure and build:
```
cmake --preset release
cmake --build --preset release
```
3. The compiled app is `build/release/notepadqq.app`. You can copy it into your Applications directory.

## Common issues

### Compiling from the command line works, but Qt Creator can't find uchardet, editorconfig or hunspell.
Make sure they are installed from brew, then set `PKG_CONFIG_PATH` as above and add the Homebrew `bin` directory
(`/opt/homebrew/bin` on Apple silicon, `/usr/local/bin` on Intel) to `PATH` in the project's build environment.
