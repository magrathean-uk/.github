# Repository page standard

Every `magrathean-uk` repository, public or private, uses this layout for its
`README.md` and its GitHub About box. The model is the TeslaMate README without its
badge row: a short header, a few facts, then documentation, features, screenshots,
licence and credits, in that order. Forks of other projects keep the upstream README
and About text.

## Header

```html
<p align="center">
  <img src=".github/icon.png" width="96" height="96" alt="">
</p>

<h1 align="center">Name</h1>

<p align="center">One sentence: what it is and who it is for.</p>

<p align="center">
  <a href="https://example">Website</a> ·
  <a href="https://github.com/magrathean-uk/NAME/tree/main/docs">Documentation</a> ·
  <a href="https://github.com/magrathean-uk/NAME/releases">Releases</a>
</p>
```

The icon path is relative to the README, so a README kept in `.github/` uses
`src="icon.png"`. A README that is also published elsewhere (a package page, for example)
needs an absolute `raw.githubusercontent.com` address.

- Icon: only when the product has a real icon (an app icon or the Magrathean brand
  mark). Store it as `.github/icon.png`, 256 × 256 PNG with transparent rounded
  corners (radius 22.37 %). Tools, prototypes and archived projects with no icon of
  their own get none: drop the `<img>` paragraph and start at the `<h1>`. No made-up
  monogram tiles.
- No badges, shields, star charts or contributor images.
- Use absolute URLs in the link row; relative `../../` paths break on GitHub.
- The link row holds only links that exist: website, documentation, install
  source (App Store, Chrome Web Store, PyPI), releases, changelog, privacy. Two to four
  links. When there are more than four, keep the first four in that order. Leave it out
  if there are none. A repository that publishes releases links to its releases page, its
  store page or its package page.

## Body, in this order

Leave out a section that has nothing true to say. Do not add others above Licence.

1. **Facts.** Three to five bullets straight after the header, no heading: platform,
   language, where data lives, what it talks to. Bold the key noun only.
2. **Status** (optional). One GitHub alert (`> [!NOTE]` or `> [!WARNING]`) for
   pre-alpha, prototype, private or unmaintained work. One or two sentences.
3. `## Documentation`. Where the docs are. If they fit, a short *Getting started*:
   requirements and at most about ten lines of commands. Long reference material
   lives in `docs/`, linked from here. End with one line that says where to get help,
   linking to the repository's `SUPPORT.md` or to the shared one at
   `https://github.com/magrathean-uk/.github/blob/main/SUPPORT.md`.
4. `## Features`. Bullets, one line each where possible. `###` subgroups when there
   are more than about eight.
5. `## Screenshots`. Only images committed to the repository or the website. At most
   three; link to the rest.
6. `## Security`. One line that links to the repository's own security page,
   `https://github.com/magrathean-uk/NAME/security`, not to the shared policy.
   Omit on private repositories.
7. `## Licence`. Licence name and file link. Independence disclaimer here when the
   project works with another company's product. End with a link to the
   [legal notice](https://github.com/magrathean-uk/.github/blob/main/LEGAL.md).
8. `## Credits`. Author, notable upstream projects. Optional.

The account profile (`magrathean-uk/magrathean-uk`) is a grouped product index: the
same header, then one `##` section per group: Apple apps, Self-hosted and browser,
Tools and services, Games. Products people install and use (apps, self-hosted
services, extensions, games) sit in a three-column grid: 64 px icon, linked name, one
short line of plain text (not `<sub>`: GitHub sets its line height to 0, so a wrapped
line overlaps). Command-line tools, libraries and web services go in a bullet list
(linked name, one line), icon or not. No empty grid cells: a short last row simply ends.
The contribution graph comes last, folded in a closed `<details>`. It is the only page
with a graph. Pin the six Apple apps on the profile (pins are set in the GitHub web UI).

Private and operational repositories (infrastructure, internal tools) keep the same
header and order; their *Documentation* section is an index of the operating docs.

## Writing

- Plain UK English. Short sentences. Say what it does, not how it feels.
- No marketing words: powerful, seamless, blazing, robust, cutting-edge, effortless,
  leverage, unlock, elevate, "designed to", "whether you're".
- No emoji, no decorative horizontal rules, no "Why X?" or "Overview" sections that
  repeat the tagline, no closing summary.
- Say each thing once. The tagline, About text and first fact bullet must not repeat
  one another word for word.
- No agent narration ("This README", "In this repository you will find"), no internal
  notes, no AI-model or tool names unless the product is about them.
- Versions are never hard-coded in the README, also not in image paths. The releases link
  covers that.
- Keep it short: a typical public README is 60 to 150 lines.

## About box

- Description: one sentence, no trailing full stop, no product name prefix
  ("Tescam: ..."), no status words ("half-baked"). Matches the tagline in meaning.
- Website: the product page when there is one.
- Topics: three to eight, lower case, platform and domain (`ios`, `macos`, `swift`,
  `self-hosted`, `security`).

## Versions and releases

Products shipped to the App Store use calendar versions, `YYYY.M.N`
(`2026.12.0`, `2026.12.1`, `2027.1.0`): year, month without a leading zero (Apple
rejects `2027.01`), then a counter that starts at 0 each month. One number covers
every platform of an app. The git tag, the GitHub Release title and the changelog
heading are the same string, with no `v` prefix. Older `v1.x` tags stay as history
and are not rewritten. Other repositories may keep semantic versions, still without a
version number in the README.

## Checklist

The account profile follows its own section list, given above.

- [ ] Real product icon at `.github/icon.png` (256 × 256, rounded corners), or no icon at all.
- [ ] Header matches the snippet above; no badges.
- [ ] Sections appear in the order above; nothing above Licence that is not listed.
- [ ] No marketing words, emoji, repeated paragraphs or hard-coded versions.
- [ ] Every link and image resolves.
- [ ] About description and topics set; website set when there is a product page.
- [ ] Tag, release title and changelog heading are the same string, without a `v` (App Store products).
- [ ] Watch is set to Issues and Security alerts, so that reports reach the owner.
