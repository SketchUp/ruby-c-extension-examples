# Adding a new Ruby version

Every SketchUp release that moves to a new Ruby version needs a matching set of
headers, libraries and project configurations in this repository. Extension
authors build against these files, so they must come from exactly the Ruby build
that the target SketchUp ships with.

This guide uses these placeholders:

| Placeholder | Meaning | Example (Ruby 3.4) |
| --- | --- | --- |
| `X.Y` | Ruby major.minor | `3.4` |
| `X.Y.Z` | Full Ruby version shipped in SketchUp | `3.4.9` |
| `XY0` | Version suffix in the Windows library name | `340` |
| `OLD` | The same values for the Ruby version you build on | `3.2`, `320` |
| `UNSHIPPED` | A version in the repository that no SketchUp release shipped | `3.1`, removed when 3.2 was added |
| `YYYY` | SketchUp release that ships the new Ruby | `2027` |

The previous upgrades are good references when something is unclear:

- Ruby 3.2: `8e47ba1`..`ff085b7` (merged in `9a50772`), plus the follow-up
  `e75c6bf` on `main`
- Ruby 3.4: `1bcb6ae`..`7648cf5` (merged in PR #33)

`git log --oneline 1bcb6ae^..7648cf5` shows the Ruby 3.4 sequence.

## How the repository is organized

A new Ruby version is added **next to** the existing ones, as new build
configurations. Nothing is renamed, and nothing is removed for being old. The
repository keeps every Ruby version a SketchUp release shipped, back to 1.8,
for people who still build extensions for old SketchUp releases.

The only exception so far is Ruby 3.1. It was added in preparation, then
SketchUp went to Ruby 3.2 instead, so the 3.2 upgrade removed it (`ff085b7`,
`976c4d0`, `750eac6`; despite its title, `750eac6` removes the Ruby 3.1 Xcode
target). Remove a version only when no SketchUp release shipped it, and confirm
that with the user first.

| What | Where |
| --- | --- |
| Windows headers | `ThirdParty/include/ruby/X.Y/win32_x64/` |
| macOS headers | `ThirdParty/include/ruby/X.Y/mac/` |
| Windows import library | `ThirdParty/lib/win32/x64-ucrt-rubyXY0.lib` |
| macOS framework | `ThirdParty/lib/mac/X.Y/Ruby.framework` |
| Windows property sheet | `Ruby X.Y (x64).props` |
| Visual Studio projects | `Hello World/Hello World.vcxproj`, `SUEX_UsingSWIG/SUEX_UsingSWIG.vcxproj` |
| Visual Studio solution | `SketchUp Ruby C Extension Examples.sln` |
| Xcode project | `Hello World/SUEX_HelloWorld.xcodeproj` (one target per Ruby version) |

## Before you start

1. Branch from `main`. Use `dev/ruby-X.Y`, matching the earlier upgrades.
2. Get the Ruby headers, import library and `Ruby.framework` from the SketchUp
   Ruby build for the target release. Stock Ruby distributions (RubyInstaller,
   Homebrew, ruby-lang.org) are **not** a substitute. `config.h` and the import
   library are specific to how SketchUp builds Ruby.
3. Do the macOS part on a Mac. `Ruby.framework` contains symbolic links, and a
   Windows checkout normally has `core.symlinks=false`. That turns them into
   small text files, and committing those breaks the framework. Ruby 3.2 shipped
   with a `Ruby.framework/Ruby` file that was a 19 MB binary instead of a link,
   and it needed a follow-up fix (`abcf9ab`).

## Windows

### 1. Add the headers and import library

- Copy the headers to `ThirdParty/include/ruby/X.Y/win32_x64/`. The folder holds
  `ruby.h` and the `ruby/` directory.
- Copy the import library to `ThirdParty/lib/win32/x64-ucrt-rubyXY0.lib`.

Check the exact library name in the package. Ruby 3.2 first shipped as
`x64-msvcrt-ruby320.lib` and needed a follow-up commit to switch to
`x64-ucrt-ruby320.lib` (`c02688a`). Since Ruby 3.2 the name starts with
`x64-ucrt-`.

### 2. Check the MSC version guard

The top of `ruby/config.h` contains an `_MSC_VER` check. Ruby 3.2 had both a
lower and an upper bound:

```c
#if (_MSC_VER < 1920) || (_MSC_VER > 1939)
#error MSC version unmatch: 1920..1939 is expected.
#endif
```

That rejects every newer Visual Studio update, and extension authors hit it
(issue #30). It was fixed by commenting the check out (`e75c6bf`). Ruby 3.4 only
has a lower bound (`_MSC_VER < 1940`), which is fine for Visual Studio 2022
17.10 and later. Only change the check if the build fails with
`MSC version unmatch`, and say so in the commit message.

### 3. Add the property sheet

Copy `Ruby OLD (x64).props` to `Ruby X.Y (x64).props` and change two values:

- `AdditionalIncludeDirectories`: `...\include\ruby\X.Y\win32_x64`
- `AdditionalDependencies`: `x64-ucrt-rubyXY0.lib`

### 4. Add the Visual Studio configurations

Add `Debug (X.Y)` and `Release (X.Y)` x64 configurations to **both** projects
(`Hello World.vcxproj` and `SUEX_UsingSWIG.vcxproj`) and to the solution. The
simplest way is to copy every block that mentions `Debug (OLD)|x64` and
`Release (OLD)|x64` and rename the copy. The blocks are:

- `ProjectConfiguration`
- the `Configuration` property group (check `PlatformToolset` while you are
  there, Ruby 3.2 moved the projects to `v143`)
- the debugger property group (`LocalDebuggerCommand`, Hello World only)
- the `PropertySheets` import group, which must import `Ruby X.Y (x64).props`
- the `OutDir`/`IntDir`/`LinkIncremental` property group
- the `ItemDefinitionGroup`
- in `SUEX_UsingSWIG.vcxproj`, the per-configuration SWIG custom build
  `<Command>` entries for `Swig_input.i`

Each new configuration should appear as often as the `OLD` one. Compare
`git grep -c "(OLD)|x64" -- '*.vcxproj' '*.sln'` with the same command for
`(X.Y)`. For Ruby 3.2 and 3.4 the counts are 12, 14 and 14.

In the `.sln`, add the new configurations to `SolutionConfigurationPlatforms`
and map them in `ProjectConfigurationPlatforms` for both projects. The `Win32`
solution configurations map to the `x64` project configuration, the same as for
the existing Ruby 3.x configurations.

Set `LocalDebuggerCommand` to the SketchUp release that ships the new Ruby, for
example `$(ProgramW6432)\SketchUp\SketchUp YYYY\SketchUp.exe`. Every x64
configuration from Ruby 2.2 to 3.4 was copied with the SketchUp 2017 path, so
those debug setups don't launch the SketchUp that matches their Ruby.

### 5. Build

```
msbuild "SketchUp Ruby C Extension Examples.sln" -property:Configuration="Release (X.Y)" -property:Platform=x64
```

The extension is written to `Release (X.Y)\x64\`. Build both configurations of
both projects. The SWIG project needs `ThirdParty/bin/win32/swig`.

With Ruby 3.4 the SWIG project prints deprecation warnings about untyped data
objects (Ruby wants `TypedData`). They come from the SWIG-generated code, not
from the example, and don't stop the build. Don't silence them in the project.

## macOS

### 1. Add the headers

The headers live in `ThirdParty/include/ruby/X.Y/mac/`:

```
ThirdParty/include/ruby/X.Y/mac/
├── ruby.h
├── ruby/                       platform-independent headers
└── arm64-darwin/ruby/config.h  architecture-specific config
```

`ruby/config.h` is not the real config. It is a small shim that includes the
architecture-specific one (`6c1ef09`). If the new headers come with a full
`ruby/config.h`, move it to `arm64-darwin/ruby/config.h` and put the shim back:

```c
#ifndef RUBY_CONFIG_SHIM_H
#define RUBY_CONFIG_SHIM_H 1

#include "../arm64-darwin/ruby/config.h"

#endif
```

SketchUp 2027 and later are Apple Silicon only, so there is no
`x86_64-darwin/` directory for Ruby 3.4. The older versions still have one. If a
future SketchUp ships another architecture, add its `<arch>-darwin/ruby/config.h`
next to the arm64 one.

### 2. Add Ruby.framework

Copy the framework to `ThirdParty/lib/mac/X.Y/Ruby.framework`. It must keep this
structure, where the arrows are symbolic links (git mode `120000`):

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

Leave out `Versions/X.Y.Z/lib/`, the standard library and gems. Extensions only
link against the framework. Copy with a tool that keeps symbolic links:

`X.Y` is a new directory, and rsync does not create missing parent directories.
Create it first:

```
mkdir -p ThirdParty/lib/mac/X.Y
rsync -a --exclude 'Versions/*/lib' <new>/Ruby.framework/ ThirdParty/lib/mac/X.Y/Ruby.framework/
```

Before committing, stage the framework and check that git recorded the links
as links. `git ls-files -s` reads the index, so an unstaged copy still shows
the previous modes. Every link in the tree above must be mode `120000`. A mode
of `100644` on `Ruby`, `Resources`, `Versions/Current`, or a `libruby*.dylib`
link means git stored that link as a regular file:

```
git add ThirdParty/lib/mac/X.Y/Ruby.framework
git ls-files -s ThirdParty/lib/mac/X.Y/Ruby.framework
```

### 3. Add the Xcode target

In `Hello World/SUEX_HelloWorld.xcodeproj`, duplicate the `Ruby OLD` target in
Xcode and rename it `Ruby X.Y` (`69b1b39` is the Ruby 3.4 example). Editing
`project.pbxproj` by hand also works, but Xcode normally gets the object
references right. Then check:

| Item | Notes |
| --- | --- |
| `Ruby.framework` reference | `path` is `../ThirdParty/lib/mac/X.Y/Ruby.framework`. The Ruby 3.4 copy had `../../ThirdParty/...` and failed until `7648cf5`. |
| `Ruby X.Y` group | It needs `name = "Ruby X.Y"`, not `path = "Ruby X.Y"`. A `path` makes Xcode look for a folder that does not exist. |
| `HEADER_SEARCH_PATHS` | `../ThirdParty/include/ruby/X.Y/mac` in Debug and Release. |
| `FRAMEWORK_SEARCH_PATHS` | `$(SRCROOT)/../ThirdParty/lib/mac/X.Y` in Debug and Release. |
| `ARCHS` | Must match the architectures SketchUp ships (`arm64` since SketchUp 2027). |
| `CONFIGURATION_BUILD_DIR` | `$(SRCROOT)/../Debug (X.Y)` and `$(SRCROOT)/../Release (X.Y)`. |
| `OTHER_CFLAGS` | `-fdeclspec`. |

Also make the new target part of the shared scheme,
`xcshareddata/xcschemes/SUEX_HelloWorld.xcscheme`, and check that it lists a
`BuildActionEntry` for every target you expect it to build. The Ruby 3.4 target
was left out of the scheme when it was added.

The build output folders (`Debug (X.Y)`, `Release (X.Y)`) are generated and
already ignored by the `Debug (*.*)/` and `Release (*.*)/` patterns in
`.gitignore`. So are `Hello World/build/` and `xcuserdata/`.

### 4. Build

```
cd "Hello World"
xcodebuild -project SUEX_HelloWorld.xcodeproj -target "Ruby X.Y" -configuration Release
```

`CONFIGURATION_BUILD_DIR` puts the result in the repository root. Check its
architecture:

```
file "../Release (X.Y)/SUEX_HelloWorld.bundle"
```

See `macOS.md` for more commands.

## Documentation

- Update the SketchUp versions in `README.md` if it mentions them.
- Leave `.vscode/c_cpp_properties.json` alone unless the user says they use
  it. It only lists older Ruby versions and is not part of the upgrade.
- If an `UNSHIPPED` version is being dropped, remove its headers, library and
  framework, its property sheet, and its configurations and targets.

## Testing

Build the Hello World extension for the new configuration on both platforms and
load it in the SketchUp release that ships the new Ruby:

1. Open SketchUp with the Ruby Console.
2. `require` the built `SUEX_HelloWorld.so` (Windows) or `SUEX_HelloWorld.bundle`
   (macOS).
3. Check that it loads without errors, then call
   `SUEX_HelloWorld.hello_world`, `SUEX_HelloWorld.ruby_platform` and
   `SUEX_HelloWorld::CEXT_VERSION` and check that they return values.

Visual Studio's debug configuration does steps 1 and 2 for you through
`Ruby/launch_sketchup.rb`.

## Checklist

- [ ] Windows headers in `ThirdParty/include/ruby/X.Y/win32_x64/`
- [ ] `x64-ucrt-rubyXY0.lib` in `ThirdParty/lib/win32/`
- [ ] MSC version guard checked
- [ ] `Ruby X.Y (x64).props` added
- [ ] Debug and Release (X.Y) x64 configurations in both `.vcxproj` files and the `.sln`
- [ ] `LocalDebuggerCommand` points at SketchUp YYYY
- [ ] Windows Debug and Release builds succeed
- [ ] macOS headers in `ThirdParty/include/ruby/X.Y/mac/` with the `config.h` shim
- [ ] `Ruby.framework` in `ThirdParty/lib/mac/X.Y/`, without `Versions/X.Y.Z/lib`, symlinks intact
- [ ] Xcode target `Ruby X.Y` added and part of the shared scheme
- [ ] macOS Debug and Release builds succeed
- [ ] Only `UNSHIPPED` versions removed, if any, after confirming with the user
- [ ] Extension loads in SketchUp YYYY on both platforms
