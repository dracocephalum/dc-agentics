# Repository initialization

Applies when asked to initialize, scaffold, or set up a repository at a given
root path.

Currently supports **.NET (dotnet core)** as the one toolchain, and a
repository with **no toolchain**: one that holds documents and builds
nothing. For any other toolchain, stop and say so rather than improvising.

## Confirm before doing anything

Ask once, in one message, for everything that has no default and is not
already in the request; never re-ask what the user has given. Everything with
a default is applied without asking and reported in the closing summary
([`verify.md`](verify.md)), which also says where each value lives so it can be changed. A
default the user may well want to revisit — the licence, the mode — is a line
in that summary and, where it is a real decision, an entry in the target's
`TODO.md`; it is not a question up front.

An existing document is a legitimate source for any of the asked values — a
README already in the repository, or one the user points at. Quote back what
you took and confirm it; asking blind for something already written down is
the worse question.

| Input | Default if unstated |
|---|---|
| Repository root path | *required — never guess* |
| Toolchains | ask — .NET, or none for a repository that holds only documents; never inferred from an empty folder. A request that names what is built, "a C# repository", has answered it. Recorded as a list, `repository.toolchains`: `[dotnet]`, or `[]` for none. With none, three of the inputs below are not asked, and each says so |
| Role | `none`, an ordinary repository. `organization` when the request says the repository is to hold an organization's profile and rules; *Toolchains* is then none and is not asked, and the organization's name and its one sentence are, which the profile and the rules open with. [`payload/agentics/rules/organization/organization.md`](payload/agentics/rules/organization/organization.md), and stage 3 for what is written |
| Organization | none. Where the request or the remote says the repository belongs to an organization, which the host's file says how to tell, for GitHub [`payload/agentics/rules/organization/github.md`](payload/agentics/rules/organization/github.md), ask once for the address of its rules, or that it has none; never guess one. Recorded as `organization.name` and `organization.rules` |
| Layout mode | ask — `standalone` or `monorepo`, see [`payload/agentics/rules/layout.md`](payload/agentics/rules/layout.md). Not asked with no toolchain: there is no component to place, and `standalone` is recorded — *A repository of documents*, same file |
| Category of the first component | ask, **monorepo only** — `libraries/`, `services/`, and so on from `layout.md`; standalone has no categories, so it is not a question there |
| Namespace prefix | ask — e.g. `Contoso`; never invent one. Not asked with no toolchain: nothing there is named by it, and `repository.namespace` is recorded empty, `""` |
| One-line purpose | ask — lands in `AGENTS.md` and `README.md`; never invent one |
| Publish-safe | `true` — other repositories, projects, customers, systems and people are referred to by role, and no communication with one is recorded; `false` only when the user says the repository will never be public; [`settings.md`](settings.md) |
| Source-control mode | `local` — `auto`, `local`, or `manual`; [`settings.md`](settings.md) |
| Change tracking | ask — GitHub Issues, yes or no; `none` means branch names and PR titles carry no ticket; [`settings.md`](settings.md) |
| Licence | `none` — recorded, summarised, and left as a decision in `TODO.md`; [`settings.md`](settings.md) |
| The lint on this machine | ask, where `markdownlint-cli2` is not on the `PATH` and `npm` is: install the version the scrub's script pins, `lintversion` in `agentics/scripts/scrub.sh`: `npm install --global markdownlint-cli2@<that version>`, which spares every lint the seconds `npx` takes to start it. Refused, or no `npm`: `npx` fetches it at each lint, as before. Not recorded: it is the machine's, and the scrub's script uses whichever it finds |
| Versioning and a pipeline | ask — now or later; later is the default and a complete answer. Now adds what [`payload/agentics/rules/delivery/delivery.md`](payload/agentics/rules/delivery/delivery.md), *Adopting it*, asks; later leaves an entry in `TODO.md`; [`settings.md`](settings.md). Not asked with no toolchain: there is nothing to version or build, the `delivery:` block stays as shipped, and no entry is left |

## What ends up in the repository root

    AGENTS.md                    generated from agentics/templates/root-AGENTS.md
    LICENSE, NOTICE              only if the user chose a licence (settings.md)
    README.md                    generated from agentics/templates/root-README.md; human entry point
    .agentics.yaml            settings agents read: source-control mode, every init choice, toolkit commit (settings.md)
                                 the commit is what a later sync reports from; syncs are supported from the
                                 toolkit's support.baseline onward, and re-initialization is the path below it
    TODO.md                      open items; init writes anything unresolved here (settings.md)
    <Prefix>.<Name>.slnx         the solution, named after the first project (build.md); .NET only
    src/, test/                  the first project and its tests (build.md); .NET only
    agentics/templates/              root-AGENTS.md, root-README.md — the sources of the two above, kept
                                 component-README.md, category-README.md — used by /new
                                 rules-AGENTS.md — the start of docs/rules/AGENTS.md, the repository's own
                                 rules index, created with its first rule; a sync reads it, never writes it
                                 the pipelines dev.yml and ci.yml, and under dotnet/ Version.props, Packaging.props
                                 and the pipelines' shared build.yml — copied out when versioning and a pipeline are adopted, now or
                                 later (agentics/rules/delivery/delivery.md)
                                 dotnet/platforms.yml — the unit tests on another machine, started by hand; copied
                                 out when a repository wants it (agentics/rules/delivery/checks-on-demand.md)
                                 dotnet/package-page.md — a package's own page, copied beside a project as PACKAGE.md
                                 component-LICENSE.md — the terms file of a component that holds derived work
                                 organization-profile.md, organization-rules.md — the profile and the rules of an
                                 organization, copied out in the organization's repository alone (documents.md)
                                 dotnet/manifest — the rules and templates that are .NET's; dotnet/toolchain.yaml — what
                                 the toolkit needs to know of .NET; dotnet/root/ — its root files,
                                 listed below; dotnet/root-AGENTS.md — its parts of AGENTS.md (documents.md)
                                 all of them kept in both modes (documents.md)
    .editorconfig                editor conventions (root = true)
    .gitattributes               line-ending normalization  (dotnet new)
    .gitignore                   ignore rules               (dotnet new)
                                 these three whatever the toolchains (copy.md)
                                 and, for .NET, out of agentics/templates/dotnet/root/ (copy.md); a repository
                                 with no toolchain has none of them, down to stylecop.json:
    Directory.Build.props        build defaults + StyleCop import
    Directory.Build.targets      short commit hash + dirty marker in the informational version
    Directory.Packages.props     central package versions   (CPM only)
    Tests.props                  test-only packages (*.Tests projects)
    global.json                  opts dotnet test into Microsoft.Testing.Platform, which xunit v3 runs on
    BannedSymbols.txt            banned clock APIs, live; non-test projects only
    nuget.config                 package sources + source mapping (supply chain)
    allowed-licenses.json        dependency licence allow-list (SPDX)
    license-overrides.json       verified licences for URL-only packages, and the claims behind accepted exceptions
    .config/dotnet-tools.json    local tool manifest: nuget-license
    StyleCop.props               analyzer reference + wiring
    stylecop.ruleset             rule severities
    stylecop.json                StyleCop settings
    agentics/scripts/scrub.sh        the quick scrub's commands, for agentics/rules/scrub.md; replaced by a sync
    agentics/rules/                  exactly as in payload/agentics/rules/; the toolkit's, replaced whole by a sync
      dependencies.md
      derived-work.md            what is made from another's code or data, and their terms
      saved-copy.md              another's work kept as it was published, and the patches a run of it needs
      organization/              organization.md (rules), github.md (mechanics): an organization, its
                                 repository, and a repository moved into one or begun again there
      layout.md                  the component, standalone + monorepo, categories, naming of folders,
                                 a repository of documents
      layout/dotnet.md           the .NET half: solutions, projects, build files, test projects
      scrub.md                   the recurring consistency + drift checks
      optimize.md                what the documents cost to read: measure, compact, defaults
      security-reminders.md      privacy + data-security checklist
      change-tracking/         change-tracking.md (rules), github.md (mechanics)
      delivery/                  delivery.md (rules), dotnet.md (the toolchain), github.md (the host),
                                 checks-on-demand.md (what no change starts)
      source-control/            source-control.md (rules), github.md (mechanics)
      coding/code-review.md
      coding/architecture.md     boundaries: the core, its adapters, what crosses a seam
      coding/where-facts-live.md one home per fact: doc comment, body, design document, README
      coding/command-line.md     a tool's commands, options, settings keys and files
      coding/measuring-speed.md  a change made for speed, and the measurement that shows it
      coding/csharp/             coding rules, and on a trigger of their own EF Core, unit tests, waits, names, JSON, gRPC; new-project, code-review
      coding/markdown/markdown-review.md
    .claude/skills/
      change-tracking/SKILL.md   Claude Code shim: /change-tracking new|find
      checks/SKILL.md            Claude Code shim: /checks list|new <kind>|run <check>|read [run]
      new/SKILL.md               Claude Code shim: /new [project|component] <name>
      optimize/SKILL.md          Claude Code shim: /optimize [measure | compact | defaults <model>]
      review/SKILL.md            Claude Code shim: /review [PR# | branch | paths | comments PR#]
      scrub/SKILL.md             Claude Code shim: /scrub [paths...]
      source-control/SKILL.md    Claude Code shim: /source-control start|commit|pr|setup
      upgrade/SKILL.md           Claude Code shim: /upgrade — the layout conversion needs no toolkit checkout
    .github/
      PULL_REQUEST_TEMPLATE.md   prompts for a PR opened in the web form; the source-control rule governs the body
      rulesets/protect-main.json default-branch ruleset: PR-only, squash, no force-push
    .markdownlint.yaml           markdown mechanics; the review checklist relies on it
    .serena/
      project.yml                Serena project config (auto; non-blocking; none with no toolchain)

## Stages

In order; each file is one stage, and each ends where the next begins. The
step numbers restart per file.

| Stage | File | What it does |
|---|---|---|
| 1 | [`copy.md`](copy.md) | preconditions, baseline drift check, the copy |
| 2 | [`build.md`](build.md) | StyleCop and build files against the chosen mode, the two git files, the folder structure ([`payload/agentics/rules/layout.md`](payload/agentics/rules/layout.md)), the first project and its solution; known failure modes |
| 3 | [`documents.md`](documents.md) | `AGENTS.md` and `README.md` from the templates, Serena project file, local tools |
| 4 | [`settings.md`](settings.md) | merge settings and ruleset on the host, licence, `.agentics.yaml` and `TODO.md` |
| 5 | [`verify.md`](verify.md) | security pass, build and analyzer probe, licence and markdown checks, closing summary |

**With no toolchain the stages are the same five, and each says what it
leaves out**, under *With no toolchain* or in the step itself: the copy has
no root files of a toolchain and no drift check, stage 2 is the two git
files alone, stage 3 writes the two documents and nothing else, stage 4 is
whole, and stage 5 has the markdown and link checks where the build was.

Changing a StyleCop severity later is [`stylecop.md`](stylecop.md), referenced
from stage 2.
