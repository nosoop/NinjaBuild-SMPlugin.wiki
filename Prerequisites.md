A few things are needed for developing with this environment:

- A familiarity with command line tooling.
    - You don't need too much, just an understanding of calling programs and changing directories.
- The ninja build system.
    - It's small, fast, cross-platform, and isn't tied to any particular set of tools.
- Python 3.
    - Used to detect our compiler and write out the build script for ninja.
    - The script may unintentionally use some language features may only be available on newer versions of 3.x; if you find that it doesn't run on an active Python version (oldest version being 3.6 at the time of writing this), please file a bug report.
- A clean copy of the [SourceMod][] compiler.
    - Which version you'll need depends on the project, but assume latest stable if not specified.
    - An untouched compiler directory ensures build consistency by not polluting it with custom files &mdash; all non built-in dependencies should be encapsulated in the project repository (by adding the dependency as a submodule or copying the include files directly).
    - You only need the `addons/sourcemod/scripting/` directory from the SourceMod package.
    - The scripting directory doesn't need to be in `%PATH%` / `$PATH`; the script provides `--spcomp-dir`.  This also allows you to quickly switch between compiler / SourceMod versions.
    - Do not add / commit the compiler and core includes into your project; the clean compiler can be shared between projects and updated independently from your project.

## Windows (7+?)

1. Install `ninja`.
    - You can download it from the [ninja releases][] page and install it into your path, provided you know how to.
    - If you're using [Scoop][], use `scoop install ninja`.
2. Install Python.
    - You can download and install it manually from [the official site][Python].
    - With [Scoop][], `scoop install python`.
3. Download the [SourceMod][] compiler.

## Ubuntu

1. Install `ninja`.
    - `apt install ninja-build` will get you the distro's version, which may be a few versions behind current.  That should be fine enough in most cases.
    - The [ninja releases][] page has the latest standalone Linux binary, which you can instead put in your path.
2. You should already have a recent Python package installed.
3. Download the [SourceMod][] compiler.  Both 32- and 64-bit versions of `spcomp` are supported.

[ninja releases]: https://github.com/ninja-build/ninja/releases
[Python]: https://www.python.org/
[Scoop]: https://scoop.sh/
[SourceMod]: https://www.sourcemod.net/
