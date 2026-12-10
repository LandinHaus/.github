## Commands

- No build or install: the repository holds Markdown and YAML only.
- Changed-files check, before every push: `typos`, and `actionlint` when a file under `.github/workflows/` changed. CI (`.github/workflows/ci.yml`) runs the shared gates of LandinHaus/workflows.

<!-- cedarloom start -->
- Before every push, after your last edit: run the changed-files check that Commands names. Never use `--no-verify`.
- Repo rules names what is critical or elevated here beyond the generic risk classes.
- Every change keeps the targets under Every change considers working. Before changing an area with a footgun doc, read that doc.
<!-- cedarloom end -->

## Repo rules

- The files here are the defaults of every LandinHaus repository without its own: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `.github/FUNDING.yml`, `.github/pull_request_template.md` and the issue templates in `.github/ISSUE_TEMPLATE/`. `profile/README.md` is the organization's public profile page. A change here reaches all of them.
- `.github/pull_request_template.md` and `.github/ISSUE_TEMPLATE/` come from `templates/community/` of LandinHaus/workflows: change them there and sync them here with its `scripts/sync-community.sh`.

## Every change considers

- The organization profile on GitHub, in light and dark mode (the `<picture>` logo of `profile/README.md`).

## Pointers

- Commit subjects and pull request titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), as the history does.
