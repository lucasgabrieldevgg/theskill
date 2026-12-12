<p align="center"><img src="assets/logo.svg" width="72" alt="theskill logo"></p>

# theskill

> The skill collection for polishing software — process, code, prose, tests, commits, reviews.

**English** · [Português (BR)](README.pt-BR.md)

> A bundled skill collection for polishing software deliverables: process, code, prose, tests, commits, and PR reviews — now with the **craftsmanship** v2.0.0 big skill for Anti Vibe Coding (process + code + prose, merging `obra/superpowers`' methodology). Visual design became its own complete skill in the sibling [`design`](https://github.com/lucasgabrieldevgg/design) repo.

---

## What it is

`theskill` is a meta-skill: a router that triggers on any polish-quality intent and dispatches to the right sub-skill. Keeps the skills inventory lean (one entry) without sacrificing coverage.

## The seven sub-skills

| Sub-skill | Origin | What it does |
| --- | --- | --- |
| **craftsmanship** | Original big-skill synthesis in this repo — **v2.0.0** | **Anti Vibe Coding in three tracks**: PROCESS (the brainstorm→plan→TDD→systematic-debug→review→verify loop, merged from `obra/superpowers` MIT — hard gates, iron laws), CODE (slop taxonomy S1–S14, domain naming, honest comments), and PROSE/GIT (no chatbot cadence). The DESIGN track (16 banned tropes, 4 archetypes, typography/motion craft) moved to the sibling [`design`](https://github.com/lucasgabrieldevgg/design) repo so both could be complete. Ships a Cursor rules export (`exports/craftsmanship.mdc`). Sources: obra/superpowers, vibe-slop-detector, vibe-superkit, garden-skills, Pangram Labs + design lineage in the `design` repo (see `skills/craftsmanship/ATTRIBUTION.md`). |
| **impeccable** | [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) v4.5.2 (Apache 2.0) — by Paul Bakaus | Frontend interface polish: websites, dashboards, components, design systems, typography, spacing, motion, accessibility, error states, empty states. Ships with 45 reference files and browser-automation scripts. |
| **stop-slop** | [`hardikpandya/stop-slop`](https://github.com/hardikpandya/stop-slop) — by Hardik Pandya | Remove AI writing patterns: filler phrases, formulaic structures, narrator-from-a-distance voice, em-dashes, hollow hedging. |
| **code-impeccable** | Original to this repo | Code polish without behavior change: naming, dead code, structure, idiomatic patterns, readability. |
| **code-review** | [`awesome-skills/code-review-skill`](https://github.com/awesome-skills/code-review-skill) (MIT) — by awesome-skills | PR reviews: architecture, performance, security, code quality, common bugs. Language-specific references for React/Vue/Angular/Svelte/Rust/TS/Go/Python/Java/C#/Swift/Kotlin/Dart/Zig and more. |
| **test-craft** | Original to this repo | Test suite polish — unit, integration, e2e, property-based: naming, precise assertions, edge cases, fixtures, isolation, anti-flakiness, test pyramid. |
| **commit-craft** | Original to this repo | Git communications: conventional commit messages, PR descriptions, release notes, changelogs. |

## How to use

1. Install the skill in your ClawHub environment.
2. Ask things like "plan and build this feature right", "this README sounds like AI, fix it", "tighten up this function", "review my PR", "are these tests any good", "write a commit message for these changes", or "this code looks AI-generated, make it human" / "de-slop my code" (those route to craftsmanship). Visual requests ("fix the design", "make it look professional", "de-slop my app") route to the sibling `design` skill.
3. The root skill routes automatically to the right sub-skill.

> **⚠️ Warning — binary download and execution (impeccable):** on first run, the `impeccable` sub-skill launcher downloads an upstream binary from <https://github.com/pbakaus/impeccable/releases> and executes it. The download only runs after SHA-256 verification against the official `.sha256` sidecar — if verification fails or cannot be performed, the launcher refuses the binary (fail-closed) and executes nothing. By installing this skill, you accept this download-and-execute behavior.
>
> **Token discipline:** each `SKILL.md` is the only always-load surface. Reference files load on demand via the routing table — loading everything at once defeats the router and burns context on rules the task never touches. Applies to craftsmanship (4 references) and code-review (30+ per-language files) alike: read the routing, load only what the work needs.

## Structure

```
theskill/
├── SKILL.md                       # root router
├── README.md                      # this file (English)
├── README.pt-BR.md                # Portuguese version
├── skills/
│   ├── craftsmanship/             # BIG SKILL: anti-vibe coding v2.0.0 (process+code+prose)
│   ├── impeccable/                # upstream: pbakaus/impeccable v4.5.2 (Apache 2.0)
│   ├── stop-slop/                 # upstream: hardikpandya/stop-slop
│   ├── code-review/               # upstream: awesome-skills/code-review-skill (MIT)
│   ├── code-impeccable/SKILL.md   # original
│   ├── test-craft/SKILL.md        # original
│   └── commit-craft/SKILL.md      # original
├── evals/evals.json               # 13 test cases
└── scripts/                       # shared helpers (future)
```

## Attribution & licensing

- **craftsmanship**: original synthesis for this repo (MIT); upstream material keeps its own licenses — see [`skills/craftsmanship/ATTRIBUTION.md`](skills/craftsmanship/ATTRIBUTION.md).
- **impeccable**: Apache 2.0, see [`skills/impeccable/LICENSE.upstream`](skills/impeccable/LICENSE.upstream). Full credit to Paul Bakaus. Upstream: <https://github.com/pbakaus/impeccable>.
- **stop-slop**: original license, see [`skills/stop-slop/LICENSE.upstream`](skills/stop-slop/LICENSE.upstream). Full credit to Hardik Pandya. Upstream: <https://github.com/hardikpandya/stop-slop>.
- **code-review**: MIT, see [`skills/code-review/LICENSE.upstream`](skills/code-review/LICENSE.upstream). Full credit to awesome-skills. Upstream: <https://github.com/awesome-skills/code-review-skill>.
- **code-impeccable**, **test-craft**, **commit-craft**: original to this repo, MIT.

---

---

## License

MIT for original content — see [`LICENSE`](LICENSE) (`theskill` root, `craftsmanship`, `code-impeccable`, `test-craft`, `commit-craft`). Sub-skills `impeccable`, `stop-slop`, and `code-review` retain their upstream licenses — see each sub-skill's `LICENSE.upstream`. `craftsmanship` merges upstream material that keeps its own licenses — see its `ATTRIBUTION.md`.

## Contributing

PRs welcome. Each sub-skill is self-contained under `skills/<name>/`. To add a new sub-skill: drop a new folder, add a `SKILL.md`, and update the routing table in the root `SKILL.md`.

To update the imported sub-skills from upstream:

```bash
# impeccable
git clone --depth 1 https://github.com/pbakaus/impeccable.git /tmp/impeccable-upstream
rm -rf skills/impeccable && mkdir skills/impeccable
cp -r /tmp/impeccable-upstream/.agent/skills/impeccable/. skills/impeccable/
cp /tmp/impeccable-upstream/LICENSE skills/impeccable/LICENSE.upstream

# stop-slop
git clone --depth 1 https://github.com/hardikpandya/stop-slop.git /tmp/stop-slop-upstream
rm -rf skills/stop-slop && mkdir skills/stop-slop
cp /tmp/stop-slop-upstream/SKILL.md skills/stop-slop/
cp -r /tmp/stop-slop-upstream/references skills/stop-slop/references
cp /tmp/stop-slop-upstream/LICENSE skills/stop-slop/LICENSE.upstream
cp /tmp/stop-slop-upstream/CHANGELOG.md skills/stop-slop/CHANGELOG.upstream.md

# code-review
git clone --depth 1 https://github.com/awesome-skills/code-review-skill.git /tmp/code-review-upstream
rm -rf skills/code-review && mkdir skills/code-review
cp /tmp/code-review-upstream/SKILL.md skills/code-review/
cp -r /tmp/code-review-upstream/reference skills/code-review/reference
cp -r /tmp/code-review-upstream/assets skills/code-review/assets
cp -r /tmp/code-review-upstream/scripts skills/code-review/scripts
cp /tmp/code-review-upstream/LICENSE skills/code-review/LICENSE.upstream
```
