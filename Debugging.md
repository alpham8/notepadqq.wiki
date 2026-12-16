> **Source:** This page is based on [Debugging](https://github.com/notepadqq/notepadqq/wiki/Debugging) in the wiki of
> the original Notepadqq project, written by its contributors, and updated for this fork's CMake build.

To find the presence of memory leaks, build with the `dev` preset and run:

    valgrind --tool=memcheck --leak-check=yes --smc-check=all build/dev/notepadqq

The presets `asan` and `ubsan` build with AddressSanitizer and UndefinedBehaviorSanitizer, which are much faster than
valgrind and run in CI:

    cmake --preset asan
    cmake --build --preset asan
    ctest --preset asan --output-on-failure

QtWebEngine itself trips some of AddressSanitizer's checks; run with
`ASAN_OPTIONS=detect_leaks=0:new_delete_type_mismatch=0` to see only Notepadqq's own errors.
