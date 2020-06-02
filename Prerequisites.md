A few things are needed for developing with this environment:

- A familiarity with command line tooling.
- The ninja build system.
    - It's small, fast, cross-platform, and toolchain-agnostic.
- Python 3.
    - Used to detect our compiler and write out the build script for ninja.
- A clean copy of the [SourceMod][] compiler.
    - Which version you'll need depends on the project, but assume latest stable if not specified.
    - An untouched compiler directory ensures build consistency by not polluting it with custom files &mdash; all dependencies should be available in some way from the project repository.
    - You only need the `addons/sourcemod/scripting/` directory.
    - It doesn't need to be in `%PATH%` / `$PATH`; the script provides `--spcomp-dir`.

## Windows (7+?)

1. Install `ninja`.
    - If you're using [Scoop][], use `scoop install ninja`.
    - You can also download it from the [ninja releases][] page and install it into your path, provided you know how to.
2. Install Python.
    - With [Scoop][], `scoop install python`.
    - You can download and install it manually from [the official site][Python].  Scoop is very convenient, though.
3. Install the [SourceMod][] compiler.

## Ubuntu (64-bit)

1. Install the necessary 32-bit libraries for `spcomp`:  `apt install lib32stdc++6 libc6-i386`
2. Install `ninja`.
    - `apt install ninja-build` will get you the distro's version, which may be a few versions behind current.  That should be fine enough in most cases.
    - The [ninja releases][] page has the latest standalone Linux binary.
3. Install the [SourceMod][] compiler.

[ninja releases]: https://github.com/ninja-build/ninja/releases
[Python]: https://www.python.org/
[Scoop]: https://scoop.sh/
[SourceMod]: https://www.sourcemod.net/
