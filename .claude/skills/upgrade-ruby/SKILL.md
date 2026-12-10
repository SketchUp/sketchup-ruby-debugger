---
name: upgrade-ruby
description: Upgrade the Ruby version the SketchUp Ruby debugger builds against - replace the Ruby headers, import libraries and Ruby.framework in ThirdParty, update the Visual Studio and Xcode projects, the CI branch list, the resource version and the README. Use when asked to upgrade, update or bump Ruby in sketchup-ruby-debugger, to build the debugger for a new SketchUp release, or to check what an upgrade still needs.
---

# Upgrade Ruby in the SketchUp Ruby debugger

`UPGRADING.md` at the repository root is the guide for this task. Read it in
full first and follow it. This skill adds how to carry it out with the user;
don't repeat the guide's steps from memory.

## 1. Gather the inputs

Ask the user for anything you can't determine yourself:

- The new Ruby version (`X.Y.Z`) and the SketchUp release that ships it (`YYYY`).
- Where the new Ruby headers, import library and `Ruby.framework` are. Don't
  download Ruby from the internet or use a system Ruby. The files must come from
  the SketchUp Ruby build.

Read the current version from the repository instead of asking:

- `AdditionalDependencies` in `DebugServer/DebugServer.vcxproj` gives `OLD`.
- `ThirdParty/lib/Mac/Ruby.framework/Versions/Current` gives the old full version.
- `DebugServer/Resource.rc` (UTF-16) gives the debugger version.

## 2. Check the platform

Run `uname -s` (or check the shell) and `git config core.symlinks`.

- **Windows:** do the Windows, CI, version and documentation sections. Don't
  touch `ThirdParty/lib/Mac/Ruby.framework` when `core.symlinks` is `false`,
  because the symlinks would be committed as text files. Leave the macOS
  section for the user to run on a Mac.
- **macOS:** do the macOS section, plus anything not done yet.

## 3. Make the changes

Work on a `dev/rubyXY` branch from `main`. Follow the guide section by section.
After each section, show the user a short `git status` / `git diff --stat`
summary.

Commit in the same steps as earlier upgrades, so history stays easy to compare
(`git log --oneline 53326c0d^..e238c60e` shows the Ruby 3.4 sequence):

1. `Ruby X.Y headers and libs for Windows.`
2. `Build against Ruby X.Y. (Windows).`
3. `Build Ruby X.Y branch.` (CI workflow)
4. `Ruby X.Y headers and libs for mac.`
5. `Build against Ruby X.Y. (macOS).`
6. Version bump and docs.

Prefix the messages with the Jira ticket if the user gives one. Ask before
committing, and never push. The user pushes and opens the PR.

## 4. Verify

- Diff the new headers against the source the user gave you. Ignore line
  endings (`diff -rq --strip-trailing-cr`). Expect no differences, except the
  two changes the guide allows:
  - On macOS, `ruby/config.h` may be the shim, with the full config moved to
    `arm64-darwin/ruby/config.h`. Diff that relocated file against the original
    `ruby/config.h`. The shim must match the one in `UPGRADING.md`.
  - An `_MSC_VER` guard change, and only when the build failed with
    `MSC version unmatch`. The commit message has to say why.
- Search the repository for leftover references to the old version, using the
  real numbers (for example `git grep -nE "ruby320|3\.2\.2"`). The vendored
  Ruby headers can be ignored.
- On Windows, confirm `AdditionalIncludeDirectories` in
  `DebugServer.vcxproj` does not point at a directory that is not in the new
  headers, such as `x64-mswin64_140`. Do not edit `RUBY_PLATFORM` in
  `config.h` because it uses the same name.
- On macOS, stage `ThirdParty/lib/Mac/Ruby.framework` and then run
  `git ls-files -s` on it. The command reads the index, so an unstaged copy
  still shows the previous modes. The framework links must be mode `120000`.
  A `100644` on those paths means the link was stored as a regular file.
- Build the platform you're on with the commands from `UPGRADING.md` (Debug
  and Release on Windows). If a build tool is missing, say so and give the
  user the command to run.

## 5. Report

End with the guide's checklist, marking each item as done, not done, or left
for the user (for example macOS steps from a Windows machine, or IDE testing).
