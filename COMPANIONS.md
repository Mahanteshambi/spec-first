# Companion skills (optional)

spec-first works on its own. These outside skill packs make some steps better
when they are installed. Each step that can use one says so with
"if `<skill>` is available"; when it is not, the step runs its built-in
version. Claude never installs a companion for you: at setup it lists the
missing ones once, and you decide.

## Rules

- **Optional.** Nothing in spec-first depends on a companion.
- **Skills only, no always-on hooks.** Several packs also ship hooks that run
  on every prompt, edit or turn. Install the skills alone (the commands below
  do), so a companion runs only when a step calls it.
- **Official repos only.** Look-alike copies of these packs exist. Install
  from the repos named here.
- **Not copied in.** spec-first links to the packs rather than bundling them,
  so each keeps its own license and updates.

## Use

| Pack | Skills | Where spec-first uses it | Install (skills only) |
|---|---|---|---|
| [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT) | `grill-with-docs`, `tdd` | A2 grill: you may run `/grill-with-docs` for a longer interview that also writes a glossary and ADRs (it runs only when you type it). Build step 2: `tdd` for test-first work. | `npx skills add mattpocock/skills -g -a claude-code -s grill-with-docs tdd` |
| [impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) | `impeccable` | A4 mockups: shape and critique each direction. Build: `audit` and `polish` on any slice with a screen. | `npx skills add pbakaus/impeccable -g -a claude-code -s impeccable` |
| [unslop](https://github.com/theclaymethod/unslop) (MIT, theclaymethod) | `unslop` | Cleans AI-sounding prose in the brief, spec, cards and README before you read them. Cleanup only; never on code. | `npx skills add theclaymethod/unslop -g -a claude-code` |
| [ponytail](https://github.com/DietrichGebert/ponytail) (MIT) | `ponytail-review`, `ponytail-debt` | Build step 5: `ponytail-review` on the slice's diff. Close: `ponytail-debt` lists the shortcuts the run deferred. | `npx skills add DietrichGebert/ponytail -g -a claude-code -s ponytail-review ponytail-debt` |
| [Cloudflare security audit](https://github.com/cloudflare/security-audit-skill) | `security-audit` | A3 red team, and build step 5 for any slice that touches money, auth, secrets or outside input: a security review of the slice's diff. | Clone the repo and copy `skills/security-audit` into `~/.claude/skills/` with links resolved (`cp -RL`), as its README says. |

## Optional

| Pack | When | Note |
|---|---|---|
| [hallmark](https://github.com/Nutlope/hallmark) (MIT) | A new landing or marketing page | Overlaps impeccable; impeccable stays the default for app screens. |
| [graphify](https://github.com/Graphify-Labs/graphify) (Apache-2.0) | A1 audit of a large codebase | Spends model tokens on docs and media. Leave its always-on mode off. |

## Skipped

- **taste** (`Leonxlnx/taste-skill`): aimed at marketing sites and overlaps
  impeccable and hallmark.
- **unslop by MohamedAbdallah-14**: a different project with the same name.
  Its hooks inject a rule into every prompt.
- The `code-review`, `retro` and `handoff` skills in Matt Pocock's pack:
  spec-first already has these steps.

## What the full installs add

The commands above leave these out on purpose. Add them only if you want them:

- `npx impeccable install` offers a design hook that checks every UI file the
  agent edits and runs a deeper pass when it stops.
- The ponytail plugin (`/plugin install ponytail@ponytail`) turns on its
  always-on mode, a status band and a per-turn task ledger.
- A full Cloudflare security audit (as opposed to the diff review above)
  runs many agents and takes hours on a mid-sized service. Run one only when
  you ask for it.

## Updating

`npx skills update -g` updates the skills installed with `npx skills`. For the
security audit, clone the repo again and copy the skill again.
