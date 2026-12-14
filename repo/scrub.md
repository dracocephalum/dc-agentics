# Scrubbing dc-agentics itself

Applies when asked to scrub, sweep, or audit **this repository**. For a
repository dc-agentics initialized, the shipped checklist is the whole
procedure.

**Start with the shipped checklist**,
[`payload/agentics/rules/scrub.md`](payload/agentics/rules/scrub.md), read as
though this repository were a target — the toolkit is held to what it ships.
Three adjustments, because it is not a target:

- **Judge the payload's documents against
  `payload/agentics/templates/root-AGENTS.md`, not against this repository's
  `AGENTS.md`.** The template is the table a target actually gets; this
  repository's own index lists only what an agent working *here* needs, and it
  correctly omits the C# rules because there is no C# code here. Checking
  payload docs against the wrong index reports four false orphans. This
  repository's `AGENTS.md` links into the payload by the longer
  `repo/payload/agentics/rules/...` path; that path is what its own reverse
  check must resolve.
- The settings-truth check has less to do here. This repository's
  `.agentics.yaml` has a `repository:` block of two keys, `publish-safe` and
  an empty `toolchains` — no licence, layout or namespace — because it is
  the toolkit, not a target, and is built with no toolchain. What remains
  to check is `change-tracking`, `source-control`, `delivery`, `support`
  and `guidelines`.
- **`payload/.agentics.yaml` is unfilled on purpose**, so the placeholder
  check would find eight `{{…}}` tokens in it every time. That file is a
  template in everything but name — its placeholders are filled at
  initialization — and the command below leaves it out, as `templates`; in a
  target the same file is filled, so a hit there is a real finding.

**Which depth, here.** The documents are what this repository makes, and a
rule stated twice here is copied to every repository at its next sync. So
one case is decided otherwise than the shipped rule has it:

| Situation | Depth |
|---|---|
| A scrub that runs as a step of something else | quick, as everywhere |
| Asked to scrub, with no depth said | deep, with the scope below. It is not asked: the scope bounds what it costs |
| Asked for a deep scrub by name, or before a round of syncs to the repositories that use the toolkit | deep over everything |

**The scope is what changed since the last deep scrub, and what leans on
it**: the documents changed since the commit that scrub ran at, read whole
with what they link to; and of every other document, the passages that
name one of them.

    git diff --name-only <commit>..HEAD -- '*.md'
    git diff --name-only <commit>..HEAD -- '*.md' | while read -r f; do git grep -n -F "$(basename "$f")" -- '*.md'; done

The second prints lines and not documents, and it is the lines that are
read, with what stands around each: a document that half the others name
would otherwise make the scope the whole repository. A file that was
removed or renamed is on the first list too, and the second then finds who
still names it. Two documents that did not change, and name none that did,
have not come apart since that commit, so the scope is enough and the
commit moves forward with every scrub that covers it. Where the first
command prints nothing, there is nothing to read and the scrub is quick.

**The commit is kept in the agent's local notes**, with the date and what
the scrub cost; that is where the shipped rule's "last deep scrub where its
cost is known" is found. It is a commit of the default branch: one of a
branch is gone once its change request is squashed. It is not kept in the
repository, where moving it forward would take a change request each time.
Where there are no such notes, on another machine or with another tool,
ask, and offer a deep scrub over everything, which sets it.

**The quick scrub's words here.** The payload stands in this repository
where a target has its `agentics/`, under `repo/payload/`, and the plan is
`IDEAS.md`, which holds ideas, with `TODO.md` for what is decided. Neither
says "Built": an idea is "not written" or "not settled" until something "is
written" or "now ships". So the script of the quick scrub is run here
with these, from the root:

    AGENTICS=repo/payload/agentics theirs= templates='^repo/payload/\.agentics\.yaml$' \
    plans='TODO.md IDEAS.md' \
    built='\b(?:is written|was written|has been written|is shipped|now ships|now has)\b' \
    notbuilt='not written|not settled' \
    skip='^repo/payload/|^repo/scrub\.md|TODO\.md|IDEAS\.md' \
    sh repo/payload/agentics/scripts/scrub.sh

`AGENTICS` is where the payload's folder stands in for a target's
`agentics/`. `theirs` is empty because the payload is written here: check
9 leaves out the templates alone and counts every other document as this
repository's own, so a rule stated twice in it is a finding here.
`templates` is the payload's `.agentics.yaml`, whose placeholders are
filled at initialization. Check 10's `skip` leaves `repo/payload/` out:
without it the check reports the shipped rule itself, since a document
that says which words mean "not done" has them in it, this one too.

Then the checks below, which exist only here. Report as the shipped file says:
a findings table, no fixes without being asked. What the documents cost to
read is not checked here: that is [`optimize.md`](optimize.md).

## 1. Stale paths across every file type

Markdown is not where the dangerous references live. Two found in one
restructure, neither reachable by searching `*.md`:

| File | Reference | What a stale value costs |
|---|---|---|
| `.markdownlint.yaml` | `extends: repo/payload/.markdownlint.yaml` | the shared configuration is silently dropped; the lint still runs and still reports clean |
| `NOTICE` | "Files under `repo/payload/` ... 0BSD" | the permissive grant points at a directory that does not exist |

So sweep every file, not one extension:

    grep -rn "<old-path>" . | grep -v "^\./\.git/\|/obj/\|/bin/"

Run it after **any** move or rename, and again once the rewrite is done — the
second run is the one that catches what the first rewrite missed. Also check
`.agentics.yaml` comments, the payload's `.editorconfig` and `.gitignore`,
`Directory.Build.props` and `Directory.Packages.props` under
`payload/agentics/templates/dotnet/root/`, and the root `.gitignore`: all of
them name toolkit paths in prose.

## 2. `.original` files still hash to their markers

Each forked file has a pristine `.original` sibling that hashes **directly** to
the marker in its live counterpart, with no newline normalization:

    sha256sum < repo/baselines/.editorconfig.original    # macOS: shasum -a 256

Compare against the `sha256=` field in `payload/.editorconfig`, and the same
for `.gitignore` and `.gitattributes`. This is a different check from baseline
drift: drift asks whether upstream moved, this asks whether *our* recorded
baseline is still internally consistent.

Run it whenever a forked file is edited at all — including a comment. If it
fails on a clean clone, the first suspect is line endings: the root
`.gitattributes` rule `repo/baselines/** -text` and the `.original` suffix are
what keep those files byte-exact, and [`copy.md`](copy.md), *Baseline drift
check*, explains why each is load-bearing and what removing either costs.

## 3. Payload purity

Everything under `payload/` is copied verbatim into repositories where the
toolkit's own directory structure does not exist. So:

- **No path that resolves only here.** A markdown link from a payload file must
  resolve inside a target. Toolkit paths may be *named* in prose — several
  are — but the sentence must say so, as in "in the toolkit's
  `machine/gitleaks.md`". A bare path reads as a promise the target cannot
  keep.
- **No instruction addressed to someone working on dc-agentics.** Payload prose
  speaks to an agent in a repository that merely uses the standard. A rule that
  reads naturally as advice to "you, working here" is usually misfiled — see
  *The distinction that matters most here* in `AGENTS.md`.
- **`payload/` is a mirror of a target root.** Anything in it that would not
  belong at the root of an initialized repository is in the wrong place.

## 4. Skill shim fallbacks

Each `.claude/skills/*/SKILL.md` names the document it follows — for the
rules shims, the target's `agentics/rules/...` then the toolkit's
`repo/payload/agentics/rules/...`; for `scrub`, `optimize` and `upgrade`, a
toolkit document under `repo/` as well. The shims are copied into targets, so a
wrong path ships. Also confirm each frontmatter is valid YAML: an
`argument-hint` such as `[a] [b]` opens a flow sequence and continues past it,
the whole block fails to parse, and the skill's description degrades to its
body's first line — which is how `review` shipped for weeks. Quote any value
that starts with `[`.

    grep -rn "repo/payload/agentics/rules" .claude/skills/*/SKILL.md

Every path printed must exist here, and its `agentics/rules/...` counterpart
must be the same document.

## 5. Root and payload parity

This repository runs on its own payload, through two files that claim to follow
the shipped shape:

- `.agentics.yaml` — same keys as `payload/.agentics.yaml`, minus the
  provenance and rules blocks (the toolkit has no `agentics/` to sync), the
  keys of the repository block an initialization fills (licence, layout,
  namespace, host and holder), `coverage`, which is read only where a toolchain
  has tests, `role` and the `organization` and `derived-work` blocks, which
  describe a repository the toolkit is not. A key added to the payload and not
  considered here is a divergence.
- `.markdownlint.yaml` — one line, extending the payload copy, so the two
  cannot drift. If it has grown rules of its own, that is the finding.

## 6. `initialize.md`'s root listing matches the payload

*What ends up in the repository root* in
[`initialize.md`](initialize.md) is a promise about what the copy produces.
It goes stale the moment a payload file is added without updating it — which is
exactly what happened when `change-tracking/SKILL.md` was added and the listing
kept naming three shims.

    git ls-files repo/payload | sed 's|^repo/payload/||' | sort
    ls .claude/skills

Compare against the listing, in both directions. No exclusion is needed: since
the baselines moved to `repo/baselines/`, everything under `payload/` is
genuinely copied, which is what makes this a straight comparison.
