# Upgrading the Ruby version

Every SketchUp release that moves to a new Ruby version needs a matching build
of the debugger. The debugger links against SketchUp's own Ruby, so the headers
and libraries in `ThirdParty/` must come from exactly the Ruby build that the
target SketchUp ships with.

This guide uses these placeholders:

| Placeholder | Meaning | Example (Ruby 3.4) |
| --- | --- | --- |
| `X.Y` | Ruby major.minor | `3.4` |
| `X.Y.Z` | Full Ruby version shipped in SketchUp | `3.4.9` |
| `XY0` | Version suffix in the Windows library name | `340` |
| `OLD` | The same values for the Ruby version you are replacing | `3.2`, `3.2.2`, `320` |
| `YYYY` | SketchUp release that ships the new Ruby | `2027` |

The previous upgrades are good references when something is unclear:

- Ruby 3.2: `13db320e`..`cbc67e9f` (merged in `de7312a6`)
- Ruby 3.4: `53326c0d`..`e238c60e` (merged in PR #43)

## Before you start

1. Branch from `main`. Name the branch `dev/rubyXY` (for example `dev/ruby34`),
   because the CI workflow builds branches by that name.
2. Get the Ruby headers and libraries for both platforms from the SketchUp Ruby
   build for the target release. Stock Ruby distributions (RubyInstaller,
   Homebrew, ruby-lang.org) are **not** a substitute. `config.h` and the import
   library are specific to how SketchUp builds Ruby.
3. Do the macOS part on a Mac. `Ruby.framework` contains symbolic links, and a
   Windows checkout normally has `core.symlinks=false`. That turns them into
   small text files, and committing those breaks the framework (see
   `abcf9ab` in the C extension examples repository for an earlier case).

## Windows

### 1. Replace the headers

Replace the contents of `ThirdParty/include/ruby/win32_x64/` with the new
headers. The folder holds `ruby.h` and the `ruby/` directory. Delete the old
files first so headers that were removed in the new Ruby version don't linger.

### 2. Replace the import libraries

Replace the library in both configurations:

- `ThirdParty/lib/Debug/x64/x64-ucrt-rubyXY0.lib`
- `ThirdParty/lib/Release/x64/x64-ucrt-rubyXY0.lib`

Delete the `OLD` library files.

The SketchUp Ruby build normally provides a single import library. Copy it to
both folders. The Ruby 3.4 copies differ byte by byte, but they are the same
size and import the same `x64-ucrt-ruby340.dll`.

Check the exact library name in the package. Ruby 3.2 changed it from
`x64-msvcrt-ruby320.lib` to `x64-ucrt-ruby320.lib`, which needed a follow-up fix
months later (`cbc67e9f`).

### 3. Update the Visual Studio project

In `DebugServer/DebugServer.vcxproj`, change `AdditionalDependencies` in **both**
the Debug and Release `ItemDefinitionGroup` from `x64-ucrt-rubyOLD.lib` to
`x64-ucrt-rubyXY0.lib`.

Also check `AdditionalIncludeDirectories` in both configurations. It should
point at `ThirdParty/include/ruby/win32_x64`, where `ruby.h` and `ruby/` live.
Remove a platform subdirectory such as `x64-mswin64_140` when that directory is
not in the new headers. The directory was removed in the Ruby 2.5 Windows
update (`643cf1e1`), and both later upgrades left the path in the project.

`config.h` can still define `RUBY_PLATFORM` as `"x64-mswin64_140"`. That string
is the platform tag from the SketchUp Ruby build, not an include path. Leave
it alone. The same name in the project file and in the header is a coincidence.

If SketchUp moved to a newer Visual Studio toolset, update `PlatformToolset` in
both configurations too (Ruby 3.2 retargeted to `v143` in `13db320e`).

### 4. Check the MSVC version guard

The top of `ruby/config.h` contains an `_MSC_VER` check, for example:

```c
#if (_MSC_VER < 1940)
#error MSC version unmatch: 1940 or greater expected.
#endif
```

If the check rejects the compiler the project uses, the build fails with
`MSC version unmatch`. Older Ruby versions also had an upper bound that broke
newer Visual Studio updates. The C extension examples commented it out
(`e75c6bf` in that repository). Only change it if the build actually fails, and
mention the change in the commit message.

### 5. Build

CI only builds Release. Build Debug as well, because it links the copy under
`ThirdParty/lib/Debug/x64/`:

```
msbuild Build\SURubyDebugger.sln -property:Configuration=Release
msbuild Build\SURubyDebugger.sln -property:Configuration=Debug
```

The DLLs are written to `Build\x64\Release\SURubyDebugger.dll` and
`Build\x64\Debug\SURubyDebugger.dll`. Fix any compile errors caused by changes
in the Ruby C API. Missing standard library includes are a typical cause,
because Ruby headers stop including them (`a1d148df`).

## macOS

### 1. Replace the headers

The macOS headers live in `ThirdParty/include/ruby/mac/`:

```
ThirdParty/include/ruby/mac/
├── ruby.h
├── ruby/                      platform-independent headers
└── arm64-darwin/ruby/config.h architecture-specific config
```

Replace all three. Delete anything left from the old version, such as
`rb_mjit_min_header-OLD.h`. MJIT was removed in Ruby 3.3, so that header no
longer exists.

`ruby/config.h` is not the real config. It is a small shim that includes the
architecture-specific one, the same way the SketchUp SDK ships it. If the new
headers come with a full `ruby/config.h`, replace it with the shim again:

```c
#ifndef RUBY_CONFIG_SHIM_H
#define RUBY_CONFIG_SHIM_H 1

#include "../arm64-darwin/ruby/config.h"

#endif
```

SketchUp 2027 and later are Apple Silicon only, so there is no
`x86_64-darwin/` directory any more. If a future SketchUp ships another
architecture, add its `<arch>-darwin/ruby/config.h` next to the arm64 one.

### 2. Replace Ruby.framework

Replace `ThirdParty/lib/Mac/Ruby.framework` with the new framework. The result
must keep this structure, where the arrows are symbolic links (git mode
`120000`):

```
Ruby.framework/
├── Ruby        -> Versions/Current/Ruby
├── Resources   -> Versions/Current/Resources
└── Versions/
    ├── Current -> X.Y.Z
    └── X.Y.Z/
        ├── Ruby                       the actual library
        ├── Resources/Info.plist
        ├── _CodeSignature/CodeResources
        ├── libruby.dylib       -> libruby.X.Y.dylib
        ├── libruby.X.Y.dylib   -> ...
        └── libruby.X.Y.Z.dylib -> ...
```

Only commit the files shown above. A full Ruby framework also has a
`Versions/X.Y.Z/lib/` folder with the standard library and gems. The debugger
doesn't need it, so leave it out. Copy with a tool that keeps symbolic links,
for example:

```
rsync -a --delete --exclude 'Versions/*/lib' <new>/Ruby.framework/ ThirdParty/lib/Mac/Ruby.framework/
```

Remove `Versions/OLD.Z/`. Before committing, stage the framework and check
that git recorded the links as links. `git ls-files -s` reads the index, so an
unstaged copy still shows the previous modes. Every link in the tree above
must be mode `120000`. A mode of `100644` on `Ruby`, `Resources`,
`Versions/Current`, or a `libruby*.dylib` link means git stored that link as a
regular file:

```
git add ThirdParty/lib/Mac/Ruby.framework
git ls-files -s ThirdParty/lib/Mac/Ruby.framework
```

### 3. Update the Xcode project

In `Build/SURubyDebugger.xcodeproj/project.pbxproj`, check these settings in
both the Debug and Release build configurations of the `SURubyDebugger` target:

| Setting | Notes |
| --- | --- |
| `ARCHS` | Must match the architectures SketchUp ships (`arm64` since SketchUp 2027). |
| `HEADER_SEARCH_PATHS` | `$(SRCROOT)/../ThirdParty/include/ruby/mac`. It only changes if the header layout changes. |
| `FRAMEWORK_SEARCH_PATHS` | `$(SRCROOT)/../ThirdParty/lib/Mac`. |
| `SKETCHUP_APP_PATH` | Set it to `/Applications/SketchUp YYYY/SketchUp.app`. The copy phase installs the dylib there. |
| `OTHER_CFLAGS` | Normally `-fdeclspec`. Only add warning suppressions if the build needs them. |

A newer Xcode can break the build in third-party code rather than in the
debugger. Ruby 3.4 hit this with Boost and Clang 16 (`b7392e3f`). Fix the
underlying code instead of suppressing the warning when you can.

### 4. Build

```
cd Build
xcodebuild -scheme SURubyDebugger -configuration Release -derivedDataPath output
```

The dylib is written to `Build/output/Build/Products/Release/SURubyDebugger.dylib`
and copied into `SKETCHUP_APP_PATH`. The build commands leave the shell in
`Build`, so return to the repository root before checking the architecture:

```
file Build/output/Build/Products/Release/SURubyDebugger.dylib
```

## CI

Add `dev/rubyXY` to the `push.branches` list in `.github/workflows/build.yaml`,
so the branch builds on both platforms. Both jobs upload the binary as an
artifact.

The workflow is usually untouched between upgrades, so by the next one its
GitHub Actions may be deprecated and the jobs may fail before they build. Ruby
3.4 had to update them (`275d86a1`, `e238c60e`). Check the versions of
`actions/checkout`, `microsoft/setup-msbuild` and `actions/upload-artifact`
before you rely on CI.

## Version and documentation

1. Bump the version in `DebugServer/Resource.rc`: `FILEVERSION`,
   `PRODUCTVERSION`, and the `FileVersion` and `ProductVersion` strings. The file
   is UTF-16, so edit it with the Visual Studio resource editor or an editor
   that keeps the encoding. A Ruby upgrade has been a minor version bump so far
   (1.5.0 to 1.6.0 for Ruby 3.4).
2. In `README.md`:
   - add a column for the new debugger version (for example `Stable (1.6.0)`)
     to the IDE compatibility table, and mark IDEs that have not been tested
     as *Untested*. A later commit can change that to *Good* after the testing
     below. Ruby 3.4 did that for RubyMine in `cf59b159`.
   - update the SketchUp version in the Windows and macOS paths and commands,
   - update the version in the `curl` download URL now. The file is published
     at that URL afterwards, by the release steps. Ruby 3.4 updated the URL in
     the upgrade (`b11c02be`), before the release existed.
3. Update the SketchUp year in `Development.md`, in the `SKETCHUP_APP_PATH`
   sentence. That year changes on every upgrade. Also update the file when the
   build steps themselves change (`b11c02be` did both).

## Testing

Test on both platforms with the SketchUp release that ships the new Ruby:

1. Install the debugger (see `README.md`) and start SketchUp with
   `-rdebug "ide port=6123"`.
2. Attach RubyMine and VS Code, and check breakpoints, stepping, the call
   stack and variable inspection.
3. Try `-rdebug "ide port=6123 wait"` to check that SketchUp waits for the IDE.

## Releasing

Follow the release steps in `Development.md`.

## Checklist

- [ ] Windows headers replaced in `ThirdParty/include/ruby/win32_x64/`
- [ ] Debug and Release `.lib` replaced, old ones deleted
- [ ] `DebugServer.vcxproj` links `x64-ucrt-rubyXY0.lib` in both configurations
- [ ] `AdditionalIncludeDirectories` has no path to a directory that is not in the headers
- [ ] Windows Debug and Release builds succeed
- [ ] macOS headers replaced in `ThirdParty/include/ruby/mac/`, stale files deleted, `ruby/config.h` shim in place
- [ ] `Ruby.framework` replaced without `Versions/X.Y.Z/lib`, `Versions/Current` points at `X.Y.Z`, symlinks intact
- [ ] Xcode `ARCHS` and `SKETCHUP_APP_PATH` updated
- [ ] macOS Release build succeeds
- [ ] `dev/rubyXY` added to `.github/workflows/build.yaml`
- [ ] Version bumped in `DebugServer/Resource.rc`
- [ ] `README.md` compatibility table, paths and download URL updated
- [ ] SketchUp year updated in `Development.md`
- [ ] Tested with RubyMine and VS Code on both platforms
