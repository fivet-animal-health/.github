# .github

Organisation-wide defaults for Fivet Animal Health's repositories.

GitHub uses the files here in any repository in the organisation that doesn't have its own:

- **`pull_request_template.md`**: the description every new PR starts with. It asks what the change does, how it was tested, how risky it is, and what has to happen when it's released.
- **`.github/ISSUE_TEMPLATE/`**: the choices offered when someone opens a new issue. **Bug** asks who raised it, what they were doing, what went wrong, when, and how much it hurts. **Feature request** asks who asked for it, what it should do, how it's done today, things to think about, and when it's needed. A blank issue is still available for anything else.

To change a template for every repository, open a PR here. To give one repository a different template, add a `pull_request_template.md` or an `ISSUE_TEMPLATE/` folder to that repository's `.github/` folder. A repository with its own `ISSUE_TEMPLATE/` folder gets none of the templates here. Issue templates must be in a `.github/ISSUE_TEMPLATE/` folder: GitHub doesn't find them in an `ISSUE_TEMPLATE/` folder at the top of the repository.

This repository is public because GitHub only applies these defaults from a public `.github` repository. Keep it to templates. Code, server details and anything else internal belong in a private repository, such as `handbook`.
