# CLAUDE.md

The SketchUp Ruby debugger: a native library (DLL on Windows, dylib on macOS)
that SketchUp loads with `-rdebug` so IDEs can attach over the Ruby debug
protocol. It links against SketchUp's own Ruby from `ThirdParty/`.

- Build and release steps: `Development.md`.
- Moving to a new Ruby version: `UPGRADING.md`, carried out with the
  `upgrade-ruby` skill (`.claude/skills/upgrade-ruby/`).

## Rules

- Ruby headers, import libraries and `Ruby.framework` come only from the
  SketchUp Ruby build for the target release. Never use RubyInstaller,
  Homebrew, a system Ruby or a download from ruby-lang.org.
- Never add, replace or delete files under `ThirdParty/lib/Mac/Ruby.framework`
  when `git config core.symlinks` is `false`. The symlinks would be committed
  as text files. Leave that work for a Mac.
- Don't edit the vendored Ruby headers. If one has to change (for example the
  `_MSC_VER` guard in `config.h`), keep the change minimal and say why in the
  commit message.
- `DebugServer/Resource.rc` is UTF-16. Keep the encoding when you edit it.
- Never push. The user pushes and opens pull requests.
