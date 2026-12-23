# Shared community files

GitHub shows the policies and forms in this repository on every public `magrathean-uk`
repository that has no file of its own. The account is a personal one, not an organisation.
There is nothing to build, test or lint as a program: the product is the text that visitors read.

## Layout

| Path | What it is | Where it shows |
| --- | --- | --- |
| `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md` | Default policies | Every repository without its own copy |
| `.github/ISSUE_TEMPLATE/` | Default issue forms, and `config.yml` with the contact links | Every repository without issue templates of its own |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default pull request text | Every repository without its own |
| `LEGAL.md` | Legal notice for the whole account | Only here; others link to it |
| `README-STANDARD.md` | Layout for every README and About box | Only here |
| `README.md`, `LICENSE` | This repository's own | Only here; neither is inherited |
| `.github/workflows/` | Two workflows that tag each commit on `main` as `build-<date>-<commit>` | Only here |
| `.clean-development.json` | Settings for the `clean-development` clean-up tool | Only here |

## What must stay true

- Every sentence in a shared file holds for every repository that shows it: an app, a
  command-line tool, a browser game, a fork. So never assume a particular product, language or
  runtime. A link or a rule that names a product and is true on every page is fine.
- Public issues and private reports stay apart. Each form and policy sends a vulnerability to
  the private route, because a report in a public issue exposes users before there is a fix.
- Never ask a reporter for credentials, private keys, personal data or private examples, and
  say on each form that the report is public.
- Every contact address and link is public and opens for a visitor who is not signed in.
- A repository's own file replaces the shared one completely. One issue template of its own
  switches off the whole shared set, `config.yml` included. So a rule that must hold everywhere
  has to be in those repositories' own files as well.
- A relative link in a shared file opens the file in this repository, even when the page is
  shown on another one. Say "the affected repository's own policy" where that is what you mean.
- The forms set labels, and GitHub drops a label that the target repository does not have.
  `README.md` lists the labels; keep that list and the forms the same.
- Promise no response time. `SECURITY.md` and `SUPPORT.md` say best effort, and a form must not
  promise more.
- The two workflows only add tags. They never move or delete one, so a tag always points to the
  commit it names.

## Checks

Run these from the repository root after `git fetch origin`:

```bash
git diff --check origin/main
ruby -ryaml -e 'ARGV.each { |f| YAML.load_file(f); puts "#{f} parses" }' .github/ISSUE_TEMPLATE/*.yml .github/workflows/*.yml
grep -nEo '\]\([^):]+\)|src="[^":[]+"' *.md .github/*.md
```

The first compares with `origin/main` because plain `git diff --check` sees nothing once a change
is staged. The third lists the relative links and image paths in the Markdown files: open each
target from the folder of the file that holds it. The bare `icon.png` in `README-STANDARD.md` is
an example, not a file. For a workflow change also run `actionlint`.

In a form, check by eye that every `id` and `label` is unique, that required questions are ones a
visitor can answer, and that a field with `render` is not the one asking for screenshots, because
it takes no attachments. Then look at the changed files on the pushed branch on github.com, where
GitHub renders them.

To see which repositories inherit a changed file, list the files each one has:

```bash
gh repo list magrathean-uk --visibility public --limit 200 --json name --jq '.[].name'
gh api 'repos/magrathean-uk/NAME/git/trees/HEAD?recursive=1' --jq '.tree[].path'
```

A repository inherits a file from the first three rows of the table unless it has its own in
`.github/`, the root or `docs/`. For the issue forms, any one template of its own counts.

## What needs the owner's approval first

- **A merge or push to `main`.** It changes the public pages of all inheriting repositories at
  once and starts the tagging. Work on a branch and open a pull request; the owner merges it.
- **Legal wording.** Propose it in an issue; the owner makes the edit, because it binds
  MAGRATHEAN UK LTD, which publishes the repositories. It is in
  `LEGAL.md`, `LICENSE`, "Licensing and sign-off" and the paragraph on who may contribute in
  `CONTRIBUTING.md`, "Scope" and "Handling" in `SECURITY.md`, "Enforcement" in
  `CODE_OF_CONDUCT.md`, the best-effort statement at the end of `SUPPORT.md`, "Licence" in
  `README.md`, and the contribution and sign-off lines of the pull request template.
- **Starting a workflow by hand, or changing its triggers or permissions.** Both workflows can
  write to this repository.
- **Repository settings**, such as private vulnerability reporting, labels or rulesets. They are
  not in Git, so a change leaves no diff to review.

Keep the last three apart from editorial changes, in an issue or pull request of their own.

## Where things are decided

The files themselves are the record: `README-STANDARD.md` for pages, `LEGAL.md` for legal
matters, `README.md` for how the defaults work. Open questions are GitHub issues.

## Done means

- The checks above pass and the change was previewed as GitHub shows it.
- The policies, the forms, the table in `README.md` and `LEGAL.md` still agree with each other.
- The pull request says which repositories inherit the change and which have their own file, and
  names any check that could not be run.
- The change names no path outside this repository, no repository that is not public, and no person.
