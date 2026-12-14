# Host settings, licence, and the settings file

Stage 4 of [`initialize.md`](initialize.md): the choices that live outside the build
— merge behaviour on the host, the licence, and the settings file that
records every choice made so far. Fill the settings file last.

## 1. Merge settings — when the repository is on GitHub

If a GitHub remote exists (or once it does), apply the merge behaviour the
pull-request rules assume — squash only, delete the branch on merge — and,
after the first push, the default-branch ruleset. The three commands are in
[`payload/agentics/rules/source-control/github.md`](payload/agentics/rules/source-control/github.md),
*Repository settings — once, after the repository exists on GitHub*;
`/source-control setup` runs them.

The ruleset is refused on a private repository under GitHub Free; that is the
user's choice to make (Pro, public, or none), not a step to skip silently —
it goes under *Decisions pending* in the target's `TODO.md` with the three
options and the command to run once one is taken.

Details and the verification query are in
[`payload/agentics/rules/source-control/github.md`](payload/agentics/rules/source-control/github.md).
If there is no remote yet, skip, say so, and add an *Initialization* entry to
`TODO.md` naming the three commands; `/source-control setup` runs them later.

## 2. Licence — default `none`, never assumed

A repository with no `LICENSE` file is all rights reserved, which is the
normal state of a private company repository; a repository meant to be shared
gets one. Unless the request names a licence, apply `none`: record it in
`.agentics.yaml`, add *Choose a licence* under *Decisions pending* in the
target's `TODO.md` with the two options below, and flag it in the closing
summary. When the user has chosen, two things are needed:

1. **Which licence.** `Apache-2.0` (patent grant, trademark clause,
   contribution terms — the default for anything shared) or `MIT` (shorter;
   attribution only). Anything else is the user's own choice, fetched the
   same way.
2. **The copyright holder** — the legal owner of the work: the person's name,
   or the company when the work is made for it. A GitHub handle is acceptable
   for a personal project; a legal name is what a notice is for. Never guess,
   and never take it from the git identity.

Then, at the target root:

    gh api licenses/apache-2.0 --jq .body > LICENSE      # verbatim text; or licenses/mit

MIT carries `[year]` and `[fullname]` placeholders — fill both. The Apache
text names nobody; put `Copyright <year> <holder>` in a `NOTICE` file beside
it. Fill the *Licence* section of the generated `README.md`, or delete it when
the answer was `none`. Nothing from the toolkit needs a notice in the target:
the payload is offered under 0BSD.

Verify: `gh repo view --json licenseInfo` reports the chosen licence once the
file is on the default branch — GitHub detects it from the verbatim text, so
an edited Apache text shows as *Other*.

## 3. Settings file and TODO

`.agentics.yaml` and `TODO.md` arrive with the payload copy. The settings
file is what agents read before any source-control action and what a future
update of the repository diffs from; every choice made above is recorded in
it, so fill it last, when the choices are final.

The `scrub:` block is not asked about and stays as shipped, every value empty:
the script's defaults hold until the repository has words or places of its
own, [`payload/agentics/rules/scrub.md`](payload/agentics/rules/scrub.md).

One block is **not** filled in, because it describes the toolkit rather than
the target and travels with the payload as fixed values. Leave it alone: the
`guidelines:` block, which records the model line the shipped rules were
written and verified against.

Fill every quoted double-brace placeholder in `.agentics.yaml` — `LAYOUT`
and `PREFIX` are the answers already given for the layout mode and the
namespace prefix, and the rest are named below; the
unquoted values are defaults, already correct unless a step above changed
them (`publish-safe`, `source-control.mode`). Three
values are the agent's own and must not be guessed: the tool it runs in
(`Claude Code`), the model identifier (`claude-fable-5-1` form), and the
toolkit commit — `git -C <toolkit> rev-parse --short=12 HEAD`, with `-dirty`
appended when `git -C <toolkit> status --porcelain` prints anything. `initialized`
is today, `yyyy-mm-dd`.

**With no toolchain, three values of the `repository:` block are set and not
asked**: `toolchains` is `[]`, `layout` is `"standalone"` and `namespace` is
`""`. `standalone` is the mode with no category folders, which is true of
the tree, and it is a value everything that reads the key already knows;
the rule is
[`layout.md`](payload/agentics/rules/layout.md), *A repository of
documents*. The `coverage:` block stays as shipped and is read by nothing
until a toolchain has tests.

**Re-align the inline comments once the values are in.** The shipped file
lines every `#` up at one column, and no placeholder is the same width as the
value replacing it, so a literal fill leaves nearly every line ragged. It is
a file people read.

`source-control.mode` is `local` unless the user asked for another; the
three modes are defined in
[`source-control.md`](payload/agentics/rules/source-control/source-control.md),
*For an agent*.

`publish-safe` stays `true` unless the user says the repository will never be
public. Never relax it on inference — private today is not the same as never
public, and the flag is one-way once the history holds internal names. The rule
it switches is
[`security-reminders.md`](payload/agentics/rules/security-reminders.md), *Names
that are not yours to publish*.

`change-tracking.tracker` is the answer to the one yes-or-no question:
`github-issues` when the repository tracks its work as GitHub Issues,
`none` when it does not (branch names and pull-request titles then carry no
ticket). A Projects board is a view over issues, kept in step by GitHub
itself, and is not recorded. The initialization itself has no ticket: the
tracker exists only once the repository does, and
[`change-tracking.md`](payload/agentics/rules/change-tracking/change-tracking.md)
states that as the one exception.

`repository.role` is `none` unless the request made the repository an
organization's own, and `organization.name` and `organization.rules` are
the answer to *Organization*: both empty for a repository that belongs to
none, the name alone where the organization has no rules of its own, and
in the organization's repository its own name and the path
`docs/organization.md`.

The `delivery:` block is the answer to *Versioning and a pipeline*. Asked
for now, follow
[`delivery.md`](payload/agentics/rules/delivery/delivery.md), *Adopting it*,
once the first project builds; it asks its own questions and sets the three
values. **The pipeline is not in the first push.** The versioning steps are
done here, with `pipeline: none`; the workflow is the repository's first
pull request, opened once the first push and the ruleset of step 1 are
done, and that change sets `pipeline`. Where initialization ends before
then — no remote yet, or a mode in which the agent does not push — the
entry below is left in `TODO.md`, reworded to the pipeline alone.

Left for later, which is the default, the block stays as shipped, and
`TODO.md` gets the entry that keeps the offer open:

    - [ ] **The repository has no version of its own and no pipeline.** It
          builds as the SDK's default `1.0.0`, and nothing builds it but its
          developers. Offered at initialization and left for later. Close
          by: `agentics/rules/delivery/delivery.md`, *Adopting it*, when
          there is something to publish or a build worth checking on every
          change - the `dev` pipeline alone for the second, and versioning
          first for the first, since the pipeline that publishes needs it.

An agent asked later to add a pipeline, publish a package or set a version
finds the entry and the rule, and asks the same questions then.

With no toolchain the question was not asked: the block stays as shipped and
the entry is **not** written, since it would describe a build the repository
does not have. An agent asked for either later still arrives at the rule,
through its row in `AGENTS.md`.

The `derived-work:` block is not asked about and stays as shipped, empty.
A repository fills it the day it gains a component made from another's
work, by
[`derived-work.md`](payload/agentics/rules/derived-work.md), step 3.

Then `TODO.md`: by now the earlier stages have added their entries — a skipped
Serena config, a refused or not-yet-applicable ruleset, the licence decision.
Anything else that was not finished, could not be verified, or was left for
a person goes in the same way, each entry with what would close it. Remove
an empty section; keep the file even when both are empty, because it is
where every later agent puts what it leaves open.

Verify:

    grep -n "{{" <repo>/.agentics.yaml                 # must return nothing
