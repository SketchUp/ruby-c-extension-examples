---
name: upgrade-ruby
description: Add support for a new Ruby version to the SketchUp Ruby C extension examples - add the Ruby headers, import library and Ruby.framework under ThirdParty, add the property sheet, Visual Studio configurations and Xcode target, next to the existing versions. Use when asked to upgrade, update or bump Ruby in ruby-c-extension-examples, to add a new SketchUp Ruby version, or to check what an upgrade still needs.
---

# Add a Ruby version to the C extension examples

`UPGRADING.md` at the repository root is the guide for this task. Read it in
full first and follow it. This skill adds how to carry it out with the user;
don't repeat the guide's steps from memory.

## 1. Gather the inputs

Ask the user for anything you can't determine yourself:

- The new Ruby version (`X.Y.Z`) and the SketchUp release that ships it (`YYYY`).
- Where the new Ruby headers, import library and `Ruby.framework` are. Don't
  download Ruby from the internet or use a system Ruby. The files must come from
  the SketchUp Ruby build.

Read the current state from the repository instead of asking:

- `ls ThirdParty/include/ruby` and `ls ThirdParty/lib/win32` show which versions
  exist. The newest is `OLD`. Keep every existing version. Only ask the user
  whether one should go if it looks like no SketchUp release shipped it.
- `ThirdParty/lib/mac/OLD/Ruby.framework/Versions/Current` gives the old full
  version.

## 2. Check the platform

Run `uname -s` (or check the shell) and `git config core.symlinks`.

- **Windows:** do the Windows section and the documentation section. Don't touch
  `ThirdParty/lib/mac/*/Ruby.framework` when `core.symlinks` is `false`, because
  the symlinks would be committed as text files. Leave the macOS section for the
  user to run on a Mac.
- **macOS:** do the macOS section, plus anything not done yet.

## 3. Make the changes

Work on a `dev/ruby-X.Y` branch from `main`. Follow the guide section by
section. Prefer copying the `OLD` configuration blocks and renaming them over
writing new ones, so the new version stays identical in structure. After each
section, show the user a short `git status` / `git diff --stat` summary.

Commit in the same steps as earlier upgrades, so history stays easy to compare
(`git log --oneline 1bcb6ae^..7648cf5` shows the Ruby 3.4 sequence):

1. `Add Ruby headers and libs for Ruby X.Y Windows.`
2. `Add Ruby X.Y configuration for Visual Studio.` (props, projects, solution)
3. `Add Ruby X.Y headers and libs for macOS.`
4. `Add Ruby X.Y target to Xcode project.`
5. Only if the user confirmed it: removal of an unshipped version.

Prefix the messages with the Jira ticket if the user gives one. Ask before
committing, and never push. The user pushes and opens the PR.

Two mistakes that earlier upgrades made, so don't copy them:

- Don't leave the new debugger path pointing at an old SketchUp. Set
  `LocalDebuggerCommand` for the new Hello World configurations to SketchUp
  `YYYY`.
- Add the new Xcode target to the shared scheme.

## 4. Verify

- Diff the new headers against the source the user gave you. Ignore line
  endings (`diff -rq --strip-trailing-cr`). Expect no differences, except the
  two changes the guide allows:
  - On macOS, `ruby/config.h` may be the shim, with the full config moved to
    `arm64-darwin/ruby/config.h`. Diff that relocated file against the original
    `ruby/config.h`. The shim must match the one in `UPGRADING.md`.
  - An `_MSC_VER` guard change, and only when the build failed with
    `MSC version unmatch`. The commit message has to say why.
- Count the configurations. Each file should mention the new version as often
  as the `OLD` one: compare `git grep -c "(X.Y)|x64" -- '*.vcxproj' '*.sln'`
  with the same command for `(OLD)`.
- Check that no existing version lost files: `git diff --stat main -- ThirdParty`
  should only list additions under the new `X.Y` folders and library.
- On macOS, stage `ThirdParty/lib/mac/X.Y/Ruby.framework` and then run
  `git ls-files -s` on it. The command reads the index, so an unstaged copy
  still shows the previous modes. The framework links must be mode `120000`.
  A `100644` on those paths means the link was stored as a regular file.
- Build the platform you're on with the commands from `UPGRADING.md`, Debug and
  Release, both projects on Windows. If a build tool is missing, say so and give
  the user the command to run.

## 5. Report

End with the guide's checklist, marking each item as done, not done, or left
for the user (for example macOS steps from a Windows machine, or loading the
extension in SketchUp).
