# micael-pires-brand: agent guide

The guide for any agent (or person) working in this repository. It is vendor-neutral: an agent product that looks for
another file name gets a local, uncommitted adapter pointing here (for Claude Code, a git-ignored `CLAUDE.md`
containing `@AGENTS.md`).

## What it is for

The brand asset library of **Micael Pires**: name, icon, logotype, email address, QR codes, business cards and
backgrounds, every variant in its own file. Micael Pires uses **the same assets, design guidelines, colors and
generator as Sharadox** (owner's rule, 2026-12-11), so the shared rules live in
[sharadox-brand's `AGENTS.md`](https://github.com/Sharadox/sharadox-brand/blob/index/AGENTS.md)
(`../sharadox-brand/AGENTS.md`: path grammar, files per folder, the variant triplet, the working agreement, the decision
log) and [sharadox-brand-generator's](https://github.com/Sharadox/sharadox-brand-generator/blob/index/AGENTS.md)
(`../sharadox-brand-generator/AGENTS.md`: SVG skeleton, attribute and style order, colors, composition math, print).
Read both; this file only adds what is specific to Micael Pires.

## Layout

- `source/generator/input/`: the hand-drawn inputs and `index.json` (the generator never changes them)
- `source/<item>/**`: the generated assets (never edited by hand)
- `source/README.md`: the owner's own short summary of the folder names (the same as Sharadox's)
- `source/license/`: the license texts, `portuguese.md` (binding) and `english.md` (translation)
- `.github/`: continuous integration and Dependabot, written by the tool's `workflow-sync` from
  `Sharadox/git-hub-action-library` (do not edit by hand)
- `package.json`: the format scripts and pnpm (pinned), so the workspace tool can `ship` and CI can `verify`; never
  published (`"private": true`). `turbo.json` is written on install by `@sharadox/turborepo-configuration-web-library`
  (kind `node`)
- `prettier.config.mjs`: the organization's Prettier configuration (`@sharadox/prettier-configuration-web-library`),
  plus `*.svg` parsed as HTML
- `LICENSE.md`: the license hub; `README.md`; `SECURITY.md`; `llms.txt`: this repository summarized for language models

## Commands

- **Install:** `pnpm install` (pnpm is pinned in `package.json`; Node is the current LTS). The generator formats the
  SVGs with this repository's Prettier, so install before generating.
- **Generate:** see [Generation](#generation).
- **Format:** `pnpm format`; `pnpm format:check` checks it (`pnpm verify` through Turborepo). The tool's `ship` runs
  it before anything is pushed.

The workspace's `sharadox` program (`node ../sharadox-tool/source/command/entry/index.ts <command>`) runs the branch
flow: `worktree-create`, `ship`, `check`, `merge`.

## Rules

Read the [workspace guide](https://github.com/Sharadox/sharadox-tool/blob/index/AGENTS.md)
(`../sharadox-tool/AGENTS.md` in the workspace) first: its rules are never broken. The ones that matter most here:

- **Build only what the owner says.**
- **Worktrees and the branch flow:** work in `~/source/.worktree/micael-pires-brand/<feature>.development`
  (`sharadox worktree-create micael-pires-brand <feature>`), never in the main folder; `ship`, `check`, `merge` into
  `development`. Never push to `index` or `development`; `index` only when the owner asks. GitHub access goes through
  the tool (the Sharadox Automation GitHub App): no tokens or helper scripts in the repository.
- **Never hand-edit generated files**; change the input, the configuration or the generator instead.
- **Names:** American English, no abbreviations, kebab case; "styles", never "themes" (color, corner and typeface
  styles). `·` (middle dot) is the text separator. No Python in the repository.
- **Secrets:** never printed, never committed. Nothing that costs money without the owner's yes.
- **License:** Sharadox Verifiable Source License (Licença de Código Verificável Sharadox), written by the tool's
  `license-update`: `LICENSE.md` is the only license file at the root; the texts are in `source/license/`. It is not
  open source: the files can be read and verified, but not freely used; the name, trademarks, logos and visual identity
  grant no rights.

## Specialist agent

An agent opened in this repository is its **specialist** (shared in practice with `sharadox-brand` and the
generator). It takes work from the **orchestrator**, the agent at the workspace root, and:

1. plans the work here and sends the orchestrator, in one round, anything only the owner can answer (each question with
   a proposed default);
2. may split the work among **doer** agents, each in its own `<feature>.development` worktree;
3. reviews their work against this file, sharadox-brand's and the workspace guide, regenerates, and ships it with the
   tool (`ship`, `check`, `merge`);
4. reports back: what changed, the pull requests and their checks, links to the regenerated assets, and anything left
   for the owner.

It changes only this repository (and, for generator work, the generator and the other brand): work another repository
needs goes back to the orchestrator.

## What this project is

The brand asset library of **Micael Pires**. Every version and element of an
asset lives in its own file. The assets are generated by
`sharadox-brand-generator` (Sharadox's configuration is its default);
this repository only holds the inputs and the output:

- `source/generator/input/` = the hand-drawn inputs. The generator never
  changes them.
  - `name/index.txt` = `Micael Pires`;
  - `email/address/index.txt` = `contact@micaelpires.com` (the website QR code
    is `https://micaelpires.com`, the email one
    `mailto:contact@micaelpires.com`);
  - `icon/square/black/brand/add/template/inkscape.svg` = the icon, drawn
    `square`;
  - `index.json` = only what differs from Sharadox (JSON Merge Patch over the
    generator's `input/default/index.json`).
- `source/<item>/**` = the generated assets.

## What differs from Sharadox (user rules, 2026-12-11)

- **No description.** There is no `description` input, so the generator skips
  it ("no input, not generated"). Assets that are logotype + description on
  Sharadox are just the logotype here: `index.json` sets `logotype.add` to
  `[]`.
- **Business card front** = the `left-to-right` logotype alone, all 3 icon
  corners, `black` and `white`:
  `logotype/left-to-right/left-to-right/sans-serif/emphasis/emphasis/<square|rounded|circle>/<black|white>/brand/add/background/business-card/square/<black|white>/background/index.pdf`
  (`index.json`: the logotype's `business-card` canvas with
  `directions: ["left-to-right"]`). The back is the QR-code email, as on
  Sharadox:
  `email/address/left-to-right/sans-serif/interactive/lowercase/<black|white>/foreground/add/qr-code/<square|rounded|circle>/<black|white>/foreground/add/background/business-card/square/<black|white>/background/index.pdf`.
  QR codes: 25×25 modules, like Sharadox's.
- **Icon** (user rule, 2026-12-11): the "MP" monogram, remade from scratch in
  Sharadox's icon guidelines from the earlier, not final version
  (`~/output/micael-pires-icon.svg`, rounded and curved). Lines 4 wide, sharp
  corners, 45° diagonals, on the 32×32 grid, with Sharadox's template guides:
  - stems `x` 0–4 (M), 14–18 (shared by M and P) and 28–32 (M), full height;
  - two diagonals 4 wide on the guide diagonals, from the top corners to the
    center (16, 16), cut flush with the edges (2√2 = 2.828427);
  - the P bowl: a circle on the line centers of the top-right quadrant
    (center (23, 9), radius 7, so outer radius 9 and inner radius 5), only its
    right half kept, joined to the middle stem by a top bar `y` 0–4 and a
    bottom bar `y` 14–18 (`x` up to 23). The right diagonal crosses it,
    leaving two counters (evenodd holes, drawn clockwise like the outline).
    The curves are SVG arcs (`A r r 0 0 1 x y`); the generator keeps them
    and rounds only the straight external corners.

  The `rounded` and `circle` versions are generated from it.

## Generation

From this repository's root, in its worktree, installed with `pnpm install`
(the generator formats the SVGs with this repository's Prettier):

```sh
cargo run --release --manifest-path ../sharadox-brand-generator/Cargo.toml
```

Then expect a clean result: check with `git status`, render previews (see
sharadox-brand's `AGENTS.md` and the generator's playbook), and run
`pnpm format:check` (the CI check). The SVGs were reformatted once to the
organization's Prettier configuration (2026-12-12; tabs and width 80 before);
every PNG and PDF stayed byte-identical and every `index.svg` rendered the
same.

## Decision log and open items (moved from the local agent memory, 2026-12-12)

The owner develops only on the server since 2026-12-12. The working agreement
in sharadox-brand's `AGENTS.md` applies here too (merge into `development` without
asking until the brand is finished, always regenerate, report with links).
Report links for this brand: the same rounded QR-code back cards under this
repository's `source/`, and the icon (`source/icon/<corner>/black/brand/index.svg`)
when it changed.

- 2026-12-11: repository created by the user for "Micael Pires": same assets,
  guidelines and colors as Sharadox; no description, so the logotype +
  description assets are just the logotype (`logotype.add: []`, and the
  business-card front only in `left-to-right`). Email
  `contact@micaelpires.com`, website `https://micaelpires.com`.
- The repository is in the Sharadox organization and allowed despite the
  hands-off rule. GitHub access goes through the workspace tool and its
  GitHub App (2026-12-12; the old local token and helper scripts are gone).
- 2026-12-11 icon correction (user): the 3 vertical stems and the 2 45°
  diagonals from the top corners to the center were right; the P bowl had to
  be curved: "draw a circle on the top right quadrant and only keep the
  right part", joined to the middle stem by horizontal bars. This matches
  the earlier, unfinished icon the user had (`~/output/micael-pires-icon.svg`
  locally). It needed arc support in the generator's corner rounding.
- Every QR and print decision follows Sharadox (see its decision log).
- Open: the user hasn't reviewed the Micael Pires cards yet; give feedback
  on the icon when asked.
