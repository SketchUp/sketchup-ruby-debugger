# Development

## Building

### Mac

    cd Build
    xcodebuild -scheme SURubyDebugger -configuration Release -derivedDataPath output

The binary will be located under: `Build/output/Build/Products/Release/SURubyDebugger.dylib`

After building, the dylib is copied into the `Contents/Frameworks` directory of
`SKETCHUP_APP_PATH`, which defaults to `/Applications/SketchUp 2027/SketchUp.app`.
Override it to install into a different SketchUp, such as a local build:

    xcodebuild -scheme SURubyDebugger -configuration Release SKETCHUP_APP_PATH="/path/to/SketchUp.app"

### Windows

Open `Build/SURubyDebugger.sln` in Visual Studio 2022 (toolset `v143`), or build
from a Developer Command Prompt:

    msbuild Build\SURubyDebugger.sln -property:Configuration=Release

The binary will be located under: `Build\x64\Release\SURubyDebugger.dll`
(`Build\x64\Debug\` for the Debug configuration).

By default the build does not install the DLL. To copy `SURubyDebugger.dll`
and `SURubyDebugger.pdb` into the SketchUp program directory after each build,
uncomment the `GOTO CopyFiles` line in `Build/postbuild.bat`. It copies into the
last folder under `%ProgramW6432%\SketchUp\`, which usually needs elevated
permissions.

## Upgrading Ruby

See [UPGRADING.md](UPGRADING.md).

## Releasing

1. Update binary versions. (VS Resource Editor)
2. Build binaries for each platform.
3. Tag commit it was built from.
4. Upload binaries to GitHub Releases.
5. Update README.md to refer to new download URL and versions.

## Automation

TODO: Setup action to publish release no GitHub when creating new tag. https://trstringer.com/github-actions-create-release-upload-artifacts/
