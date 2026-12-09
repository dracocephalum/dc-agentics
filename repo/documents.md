# Documents and tool configuration

Stage 3 of [`initialize.md`](initialize.md): turn the two templates into the
repository's own `AGENTS.md` and `README.md`, write the Serena project file,
and restore the local tools.

## 1. Documentation and AGENTS.md

`agentics/rules/`, `.github/`, and `.markdownlint.yaml` arrive with the payload
copy, in both modes, exactly as they sit in `payload/` — so every relative
link between rules files resolves identically here and there. `.claude/skills/`
is copied from the toolkit root: each `SKILL.md` is a shim — frontmatter so
Claude Code can invoke it, and a pointer to its document under `agentics/rules/`,
located by repository-root-relative path with a toolkit fallback. The document
is the substance and `AGENTS.md` points every tool at it, so a team without
Claude Code loses nothing by skipping the shims.

Then generate the repository's own `AGENTS.md` at its root from
[`payload/agentics/templates/root-AGENTS.md`](payload/agentics/templates/root-AGENTS.md).
It arrived with the copy at `<repo>/agentics/templates/`, and **it stays there** —
the root's `AGENTS.md` is put together from it and transformed, leaving the
template untouched.

**The template is a frame, and each toolchain has its parts.** What any
repository's `AGENTS.md` says is in `root-AGENTS.md`. What one toolchain's
says — its folders, its build files, its names, its commands — is in
`agentics/templates/<toolchain>/root-AGENTS.md`, cut into named parts, and
the frame has a line for each name where the part belongs. From the target's
root, with the toolchains of `repository.toolchains` in `tcs`, separated by
spaces:

    awk -v dir=agentics/templates -v tcs="dotnet" '
      function part(name,   n, t, i, f, l, on, any, sep) {
        n = split(tcs, t, " "); any = 0; sep = (name !~ /-rows$/)
        for (i = 1; i <= n; i++) {
          f = dir "/" t[i] "/root-AGENTS.md"; on = 0
          while ((getline l < f) > 0) {
            sub(/\r$/, "", l)
            if (l ~ /^<!-- ==== part: /) { on = (l == "<!-- ==== part: " name " ==== -->"); if (on && any && sep) print ""; continue }
            if (on) { print l; any = 1 }
          }
          close(f)
        }
        return any
      }
      { sub(/\r$/, "") }
      skip && /^$/ { skip = 0; next }
      { skip = 0 }
      /^ *<!-- ==== toolchain: .* ==== -->$/ {
        name = $0; sub(/^ *<!-- ==== toolchain: /, "", name); sub(/ ==== -->$/, "", name)
        if (!part(name) && name !~ /-rows$/) skip = 1
        next
      }
      { print }' agentics/templates/root-AGENTS.md > AGENTS.md

A name no listed toolchain has a part for leaves nothing behind, and a
repository with no toolchain gets the frame alone: the same command with
`tcs=""`. Parts that are rows of a table follow one another; the others are
a blank line apart.

**Why the template stays.** A standalone repository that later converts to a
monorepo needs the monorepo layout variant, and that text exists nowhere else.
Keeping the template is what lets a repository describe a shape it does not
yet have, without a toolkit checkout. A sync replaces `agentics/` whole, so it
stays current on its own — and so nothing in it is ever the repository's to
edit.

Transform the copy:

1. Fill every double-brace placeholder — `REPO_NAME`, `ONE_LINE_PURPOSE`,
   `PREFIX`, and `SOLUTION_NAME`, the main project the solution is named after
   (standalone only). Ask for the purpose line rather than inventing one, and
   **wrap it**: it is a sentence of prose landing in two markdown files, and a
   long one breaks MD013 in both. With no toolchain the frame holds the
   first two only.

   An existing document is a legitimate source for the purpose line, the layout
   and the prefix — a README in the repository, or one the user points at.
   Quote what you took back to them for confirmation; that is not inventing.
2. Delete the layout variant that does not apply (standalone or monorepo), and
   the surrounding `==== variant ====` comments. A repository with no
   toolchain keeps the standalone variant, which is then the three folders
   every repository has, and gains one row above them, since nothing else
   in the file says where the documents are:

       | `docs/` | the documents, a folder for each subject once there are several; each folder's `README.md` is its map |

   **Take one adjoining blank
   line with each comment.** Every variant comment sits with a blank line
   either side, so removing the line alone leaves two consecutive blanks —
   MD012, which stage 5 then reports against a file you have no reason to
   suspect.
3. Trim the folder table to folders that **actually exist**. A row for a folder
   you did not create is a false statement about the repository.
4. Delete the instruction comment at the top of the template.
5. Leave the block between `<!-- agentics:guidelines -->` and
   `<!-- /agentics:guidelines -->` exactly as it is. It is the generated part:
   every later sync rewrites it from the template and from the repository's
   own index, `docs/rules/AGENTS.md`, which exists only once the repository
   adds a rule of its own — a file under `docs/rules/` and a row in that index,
   started from `agentics/templates/rules-AGENTS.md`, never a row typed into
   the root table —
   [`payload/agentics/rules/layout.md`](payload/agentics/rules/layout.md),
   *The toolkit's rules and the repository's*. At initialization there is no
   index, so the block is the template's, with one thing taken out: the rows
   of a toolchain the repository does not list. A row is a toolchain's when
   it links into a path `agentics/templates/<toolchain>/manifest` names. For
   a repository that lists `dotnet`, the only toolchain today, nothing is
   taken out. For one with no toolchain the .NET rows are, as a sync would
   take them — from the target's root, once for each toolchain it does not
   list:

       tr -d '\r' < agentics/templates/dotnet/manifest | grep '^agentics/rules/' | while read -r p; do
         grep -v -F "]($p" AGENTS.md > AGENTS.md.rows && mv AGENTS.md.rows AGENTS.md
       done

6. In standalone mode, replace `<solution>` under *Building and testing* with
   the solution file name. In a monorepo it stays: there is no single solution
   there, and the command is generic on purpose.
7. With no toolchain, delete two sections whole, heading included: *Code
   intelligence* and *Building and testing*. Each is the frame around a
   toolchain's part and says nothing true without it: there is no project
   file for Serena to read (*Serena project config* below) and no build to
   wait for. They are the last two of the file, so take the blank line
   above the first with them, or the file ends on one. The template keeps
   both for the day the repository adopts a toolchain.

Then the repository's `README.md`, copied out of `agentics/templates/` the same way
and transformed the same way: fill placeholders, keep the matching layout
variant, delete the template comment. The template has three variants, and
a repository with no toolchain keeps the third, `DOCUMENTS`, which has no
build commands and no `src/`. It is the human entry point; `AGENTS.md`
is the agent's. The line under its title points at `.agentics.yaml` for
provenance and choices ([`settings.md`](settings.md)) and at `TODO.md` for open
items; it has no placeholders of its own.

In a monorepo, also give every category folder you create its map —
`agentics/templates/category-README.md` copied to `<category>/README.md` and
filled: `CATEGORY` is the folder name, and `CATEGORY_DESCRIPTION` is that
category's own row in `agentics/rules/layout.md`, so the two cannot disagree.
Component READMEs come from the new-project procedure..

**Every template stays, in both modes**, `category-README.md` included. A
standalone repository has no categories today and may have them tomorrow: the
layout conversion needs that map, and a repository that has to fetch it from
the toolkit is not self-describing. It also makes the reference in
`csharp-new-project.md` true in both modes rather than only one.

Verify nothing was missed:

    grep -n "{{" <repo>/AGENTS.md <repo>/README.md      # only the Licence section may still match
    ls <repo>/agentics/templates/                            # every template must still be there
    grep -n "<!--" <repo>/AGENTS.md <repo>/README.md | grep -v "agentics:guidelines"    # the two markers of the guidelines block aside, only the Licence section may still match

The generated documents must be clean; the templates they came from must be
untouched, placeholders and all. Those are opposite conditions, and checking
the wrong one is how a template gets transformed in place by accident.

**The Licence section is stage 4's, not this stage's.** `README.md` keeps
`{{LICENCE_NAME}}`, `{{YEAR}}`, `{{COPYRIGHT_HOLDER}}` and the
*Delete this section if the repository has no LICENSE file* comment until
[`settings.md`](settings.md) fills them or deletes the section — so those are
the only matches either grep may return here, and `AGENTS.md` must be clean of
both. Re-run both after stage 4, when nothing at all may match.

### Why the guideline rows are phrased as situations

Each row says *when* it applies — "when you are writing, reviewing or
refactoring C#" — because a plain-language request can be matched against a
situation and not against a filename. Keep that phrasing when adding rows.

### Where there is an organization

Two cases, and most repositories are neither. The rule for both is
[`payload/agentics/rules/organization/organization.md`](payload/agentics/rules/organization/organization.md).

**The repository belongs to an organization that has rules**
(`organization.rules` is an address). `AGENTS.md` gets the row that sends
its reader there, in a second table right after the guidelines block, which
no sync touches. Where the file has no such table yet, it starts with the
block's two column headings:

    | When you are | Read |
    |---|---|
    | Naming a repository, a package or a namespace, adding a component or a library, or judging whether something belongs here | the organization's rules, <address> |

Nothing is copied from the organization's repository, and `README.md` says
in a line which organization the repository is part of.

**The repository is the organization's own** (`repository.role` is
`organization`). It is a repository of documents, and three things more
than one:

1. **The profile**, from `agentics/templates/organization-profile.md`, at
   the path the host shows one from: on GitHub `profile/README.md`
   ([`payload/agentics/rules/organization/github.md`](payload/agentics/rules/organization/github.md)).
   Fill it as the template's comment says. Its table has a row for each
   repository the organization holds today; ask for them, or list them
   from the host and confirm.
2. **The rules**, from `agentics/templates/organization-rules.md`, as
   `docs/organization.md`. Fill what the user has decided, each decision
   with its reason, and **ask for what is not decided: never fill a
   heading from what organizations usually do.** A heading with nothing
   under it yet is left with its prompt comment and gets an entry in
   `TODO.md` under *Decisions pending*; the document is of use from its
   first decision.
3. **The row** in its own `AGENTS.md`, as above, with the path
   `docs/organization.md` in place of the address, and `organization.rules`
   set to that path.

The root `README.md` there describes the repository, the `DOCUMENTS`
variant, and says in its first lines that the organization's front page is
the profile and where that file is. Its table, and the layout table of
`AGENTS.md`, each gain a row for the folder the profile is in, on GitHub:

    | `profile/` | the organization's front page, `README.md` there; shown by the host, so every link in it is a whole address |

Both templates stay under `agentics/templates/`, as every template does.

## 2. Serena project config — automatic, non-blocking

Every initialized repository that lists a toolchain gets a Serena project
file. Most repositories are code repositories, so this is opt-out rather than
opt-in. **With no toolchain the step is skipped**: there is no symbol for
Serena to answer about, the generated `AGENTS.md` no longer names the file,
and nothing goes in `TODO.md`, since nothing is owed. The closing summary
says *not written*.

At the repository root, **always passing the languages explicitly**:

    serena project create --language csharp
    serena project create --language csharp --language terraform   # monorepo with infrastructure/

Never let it infer — [`../machine/serena.md`](../machine/serena.md) says what
inference does without a terminal. The toolkit knows the answer anyway: C#,
plus `terraform` when the repository has an `infrastructure/` folder.

That writes `.serena/project.yml`, alongside a `.serena/project.local.yml` for
per-machine overrides. Commit `project.yml`; what the shipped `.gitignore`
already covers is in `serena.md` as well.

Serena writes its own `.serena/.gitignore` the first time an agent indexes or
activates the project — which is after initialization, so it is not here yet
and cannot be committed now. It turns up untracked later; that is expected, not
a missed step.

**This step never blocks initialization.** If `serena` is not on `PATH`, is
not installed, or the command fails for any reason: report it in one line —
`Serena project config skipped: <reason>` — add the same line under
*Initialization* in the target's `TODO.md` with the command to run, and
continue with the next step. Do not install Serena, do not modify `PATH`, do not ask
the user mid-procedure. The
generated `AGENTS.md` already tells agents to fall back when Serena is absent,
so nothing downstream depends on this file existing.

Skip `serena project index` at initialization: it needs a restored solution
and there is no code yet.

Details, and the two choices behind the machine-level wiring, are in
[`../machine/serena.md`](../machine/serena.md).

## 3. Dependency licence policy

**.NET's step, skipped with no toolchain**: the three files below are .NET's
root files and are not there, and there is no package to judge. The policy
ships all the same, as `agentics/rules/dependencies.md` with its row in
`AGENTS.md`, for the day a package arrives.

`allowed-licenses.json`, `license-overrides.json` and
`.config/dotnet-tools.json` arrive in stage 1. Then:

    dotnet tool restore

That installs `nuget-license` as a repository-local tool (pinned in the
manifest, nothing global). The policy itself is
[`payload/agentics/rules/dependencies.md`](payload/agentics/rules/dependencies.md), shipped to the
repository as `agentics/rules/dependencies.md` and referenced from `AGENTS.md`.

The check runs in [`verify.md`](verify.md), not here; there are no packages to
judge until a project exists.
