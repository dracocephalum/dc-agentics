# The build files and the first project

Stage 2 of [`initialize.md`](initialize.md): the payload is at the target root, and
the .NET root files with it, copied out of `agentics/templates/dotnet/root/`. Check
the StyleCop and build files against the chosen mode, understand the two git
files, create the folder structure, and create the first project so that there
is something for stage 5 to build.

## With no toolchain

Applies where `repository.toolchains` is to be empty. There are no build
files at the root, no component and no project, so **steps 1, 2, 4 and 5 are
skipped, and the known failure modes with them**. Nothing goes in the
target's `TODO.md` for it: the entry step 5 asks of a bare scaffold records
a build that is owed, and here none is.

**Step 3 applies**, since the two git files arrive with every copy: read it
for what `.gitattributes` does to line endings, which matters as much to a
repository of markdown. Its last paragraph, on `*.cs` and `*.sln`, has
nothing to act on.

No folder is created in this stage. Where the documents go is
[`payload/agentics/rules/layout.md`](payload/agentics/rules/layout.md), *A
repository of documents*, and a folder there is created with its first
document.

## 1. The StyleCop files

Already at the target root after stage 1: `stylecop.ruleset`,
`stylecop.json`, `StyleCop.props`, `.editorconfig`. There is one ruleset, and
its header says how every severity was chosen; [`stylecop.md`](stylecop.md)
says how to change one.

`.editorconfig` declares `root = true`, so it must land at the **repository
root** — any `.editorconfig` above it is then ignored, which is the intent.

It has been reconciled with `stylecop.ruleset`: the ruleset governs the build,
`.editorconfig` governs the editor, and where they overlap the ruleset wins and
`.editorconfig` is the file that was changed to match. Do not substitute a
stock `dotnet new editorconfig` here — its `insert_final_newline = false`
contradicts `stylecop.json` and produces SA1518 on every file.

## 2. Generate the build files

Already at the target root after stage 1: `Directory.Build.props`,
`Directory.Build.targets`, `Directory.Packages.props`, `Tests.props`,
`BannedSymbols.txt`, `nuget.config`. The props files reference each other by
`$(MSBuildThisFileDirectory)` and must stay together.

`Directory.Build.targets` stamps every assembly's informational version with
the short commit hash — `1.2.3+abcdef12`, `-dirty` when the tree is not clean —
via `git describe` ahead of the SDK's own source-control step. Verified
fail-safe: no repository or no commits build clean as `1.2.3`; no `git` on
`PATH` leaves the SDK's full hash.

**Untracked files count as dirty**, which takes a second git call. `git
describe` reports only tracked modifications, so on its own it stamps a binary
as clean while a brand-new `.cs` file — untracked, in no commit — is being
compiled into it: the SDK globs `**/*.cs`, and git's own dirty flag never sees
it. A false *clean* stamp is worse than a dirty one, because the stamp exists
to say which commit a binary came from. So the target follows with `git status`
in porcelain form, and only when `describe` did not already report dirty — in
ordinary development it has, so the second call is skipped. Building does not
itself dirty a tree: `bin/` and `obj/` are ignored. Read the result back with:

    dotnet msbuild <project> -t:Build -getProperty:InformationalVersion

The `-t:Build` is not optional — the targets file sets the property while
building, so evaluating without it prints an empty line. On Windows the built
assembly can be read directly instead:

    [System.Diagnostics.FileVersionInfo]::GetVersionInfo("<path-to-dll>").ProductVersion

`strings` will not find it: the attribute is UTF-16 in the metadata heap.
A freshly initialized repository has no commit yet, so the stamp reads a plain
`1.0.0` and the hash appears from the first commit on — the fail-safe path
above, not a fault.

`nuget.config` clears inherited package sources and maps every package to
nuget.org. A private feed is added there, with its own package pattern — see
the comment in the file. `Directory.Build.props` turns on lock files: after
the first restore every project has a `packages.lock.json`, and **those are
committed** — they are what makes restores reproducible and what lets CI see
transitive packages.

`BannedSymbols.txt` is live as shipped: it bans the clock APIs the coding
rules already forbid in favour of `TimeProvider`, for non-test projects only.
A hit is a defect, not style.

Central package management is **always on**; there is no repository-wide
off. Omitting `Directory.Packages.props` leaves every `*.Tests` project
failing restore with `NU1015`, because `Tests.props` carries no versions —
only the analyzers have conditional ones ([`stylecop.md`](stylecop.md) says
where theirs come from). A request for off is declined with this paragraph.
What *is* supported is a **single project opting out** in its own `.csproj`,
verified for a library and for a test project — which then carries its own
test stack, since `Tests.props` is imported only for test projects that have
not opted out; the escape hatches, in order of preference, are in the comment
at the top of `Directory.Packages.props`.

If it is **on**, `Directory.Packages.props` must declare
`StyleCop.Analyzers` — `StyleCop.props` deliberately omits the version under CPM
and restore fails without it.

## 3. .gitignore and .gitattributes

Both arrive with the payload copy. They are the SDK templates plus our
additions, each carrying a baseline marker — see the drift check in [`copy.md`](copy.md).

`.gitignore` already includes the local-config entries the official template
omits (`*.local.json`, `.env`, and similar). Ignore entries must exist **before**
the files they cover — ignoring an already-tracked file has no effect. See
[`payload/agentics/rules/security-reminders.md`](payload/agentics/rules/security-reminders.md).

### Why .gitattributes matters here

Its first line is `* text=auto`, which normalizes line endings to LF **inside
the repository** while checking out native endings on each platform. Without it,
a repo touched from both Windows and Linux accumulates whole-file diffs where
nothing changed but CRLF/LF.

This is cheapest at initialization, on an empty repo. Adding `text=auto` to a
repository that already has tracked files does nothing to them until:

    git add --renormalize .

which rewrites every affected file in one large, noisy commit. Doing it now
avoids that entirely.

On Windows the first `git add` prints one `LF will be replaced by CRLF` warning
per file. That is the normalization working. There is nothing to fix and
nothing to suppress.

The template also sets `*.cs text diff=csharp` (better diff hunk headers) and
`*.sln text eol=crlf` (Visual Studio expects CRLF there).

## 4. Create the folder structure

Follow [`payload/agentics/rules/layout.md`](payload/agentics/rules/layout.md) for the chosen mode, and
[`payload/agentics/rules/layout/dotnet.md`](payload/agentics/rules/layout/dotnet.md) with it. Between them
they cover the standalone and monorepo trees, the kebab-case-directory / PascalCase-project naming rule,
and per-folder conventions. The two SDK-template defects that break the first
build — CPM version conflicts, and sample files that violate StyleCop — are in
`csharp-new-project.md`, which it points at.

Root configuration files exist **once**, at the repository root, in both modes.
Never copy them into component folders.

## 5. The first project

A repository with no project cannot be built, so the analyzer probe, the build
stamp and the licence check in [`verify.md`](verify.md) would each have nothing
to run against. This stage therefore ends by creating one, following
[`payload/agentics/rules/coding/csharp/csharp-new-project.md`](payload/agentics/rules/coding/csharp/csharp-new-project.md).
That procedure also creates the solution, since a solution is named after its
main project and so cannot exist before it.

**Derive the name rather than asking for it.** The namespace prefix, plus the
repository directory name with hyphens removed and each segment capitalized,
dropping a leading segment that is an owner or vendor tag rather than part of
the name: `dc-widgets` with prefix `Contoso` gives `Contoso.Widgets`. It is a
default like any other — reported in the closing summary, not asked up front,
because renaming a project on its first day costs nothing.

Kind: `library`, unless the purpose line plainly names a service, a job or a
tool. The procedure writes the first real test as well, which is what makes
the test-count check in [`verify.md`](verify.md) mean anything.

**Skip this when the repository already has code** — the project and its
solution exist. Skip it too when the user asked for a bare scaffold, and record
under *Initialization* in the target's `TODO.md` that the build, the analyzer
probe and the licence check are unrun until a first project exists.

## Known failure modes

| Symptom | Cause |
|---|---|
| Build green, no diagnostics ever | ruleset path wrong, or `StyleCop.props` never imported |
| `NU1008` | package `Version` supplied while CPM is active |
| Package version not found on restore | `StyleCop.Analyzers` missing from `Directory.Packages.props` |
| Settings ignored | `stylecop.json` not registered as an `AdditionalFiles` item |
| Subtree silently unstyled | a nested `Directory.Build.props` replaced the root one |
| Ruleset fails to load | a `<Rule>` element was commented out; its trailing description comment does not nest |
