<p align="center">
  <img src=".github/icon.png" width="96" height="96" alt="">
</p>

<h1 align="center">Magrathean UK shared GitHub defaults</h1>

<p align="center">Community policies and issue and pull request templates for every repository that does not publish its own copy.</p>

<p align="center">
  <a href="https://github.com/magrathean-uk/.github/blob/main/LEGAL.md">Legal</a> ·
  <a href="https://github.com/magrathean-uk/.github/blob/main/README-STANDARD.md">Repository page standard</a>
</p>

- Applies to every [Magrathean UK](https://github.com/magrathean-uk) repository without a matching file of its own. The issue forms and their `config.yml` count as one set.
- GitHub shows an inherited file; it does not copy it into the repository.
- `README.md` and `LICENSE` are not inherited: every repository keeps its own.
- The issue forms use the `bug`, `enhancement` and `documentation` labels, so a repository using them needs those labels.

## Documentation

| File | Purpose |
| --- | --- |
| [Repository page standard](README-STANDARD.md) | Layout for the README and About box of every repository that is not a fork |
| [Contributing](CONTRIBUTING.md) | Propose a change and understand licensing of contributions |
| [Security](SECURITY.md) | Report a vulnerability privately |
| [Support](SUPPORT.md) | Get help with a repository or a product |
| [Code of conduct](CODE_OF_CONDUCT.md) | Participation and enforcement |
| [Legal notice](LEGAL.md) | Publisher, licences, trade marks and contributions across the account |
| [Issue forms](.github/ISSUE_TEMPLATE/) | Report a defect or a documentation problem, or propose an improvement |
| [Pull request template](.github/PULL_REQUEST_TEMPLATE.md) | Explain a change and how it was checked |

The issue forms and `config.yml` are inherited together or not at all. What counts is the
repository's own `.github/ISSUE_TEMPLATE/` folder:

| Valid files of its own there | What its issue page uses |
| --- | --- |
| None | The whole shared set: the forms and the contact links |
| Only `config.yml` | Only that file: none of the shared forms, nor their warnings about public data |
| Only an issue template | Only that template: no shared form and no shared help or security link, and a blank issue is offered |

So to change only a contact link, or to add or change one form, first copy every file from
[this folder](.github/ISSUE_TEMPLATE/), then edit the copies. Later changes made here do not
reach the copies. Use `https://` addresses in `contact_links`, because GitHub leaves out
`mailto:` links. See [GitHub's default community-file rules](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

External contributions are accepted only for public repositories, under that repository's own
licence. Private and proprietary repositories are maintainer-only. See
[CONTRIBUTING.md](CONTRIBUTING.md).

To change a default, edit the Markdown policies or the forms under `.github/ISSUE_TEMPLATE/`
and keep the advice useful across every project, without assuming a language, runtime or
product. Check Markdown links and headings, check issue-form YAML for valid syntax, unique
field IDs and required fields, and check that the policies and templates still agree. There is
no build, test or lint command; preview the affected Markdown and forms instead.

For a non-sensitive defect, use the affected repository's issue tracker. For a problem with
these shared defaults, use [this repository's issues](https://github.com/magrathean-uk/.github/issues).

For a question, or if you have no GitHub account, see [Support](SUPPORT.md#other-enquiries).

## Security

Report a vulnerability privately on this repository's [security page](https://github.com/magrathean-uk/.github/security).

## Licence

This repository's own text and templates are proprietary; all rights reserved. See
[LICENSE](LICENSE). It is not a default licence for other repositories; each project sets its
own. [LEGAL.md](LEGAL.md) holds the account-wide legal notice, including names, other
companies' names and how contributions are licensed.

## Credits

Maintained by MAGRATHEAN UK LTD. General enquiries: <contact@magrathean.uk>.
