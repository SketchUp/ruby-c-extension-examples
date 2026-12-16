# CLAUDE.md

Example Ruby C/C++ extensions for SketchUp, plus the Ruby headers and libraries
for every SketchUp Ruby version that extension authors build against. Each Ruby
version has its own folders under `ThirdParty/`, its own Visual Studio
configurations and its own Xcode target.

- Project setup notes: `README.md` and `macOS.md`.
- Adding a new Ruby version: `UPGRADING.md`, carried out with the
  `upgrade-ruby` skill (`.claude/skills/upgrade-ruby/`).

## Rules

- Ruby headers, import libraries and `Ruby.framework` come only from the
  SketchUp Ruby build for the target release. Never use RubyInstaller,
  Homebrew, a system Ruby or a download from ruby-lang.org.
- Never add, replace or delete files under `ThirdParty/lib/mac/*/Ruby.framework`
  when `git config core.symlinks` is `false`. The symlinks would be committed
  as text files. Leave that work for a Mac.
- A new Ruby version is added next to the existing ones. Don't rename,
  repurpose or remove the files, configurations or targets of a version that a
  SketchUp release shipped.
- Don't edit the vendored Ruby headers. If one has to change (for example the
  `_MSC_VER` guard in `config.h`), keep the change minimal and say why in the
  commit message.
- Never push. The user pushes and opens pull requests.
