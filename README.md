# tillhub/.github

Organization-wide defaults for every repository in the `tillhub` GitHub organization.

GitHub uses the files here for any repository that does not have its own file of the same type. This repository has to be public for that to work. It holds no internal repository names, credentials or customer data, and it must stay that way.

## Pull request template

[`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) pre-fills the description of every new pull request in a repository without a template of its own.

It has six sections to fill in, an optional diagram section and a checklist:

| Section | What to write |
|---|---|
| Jira Ticket | A link to the ticket, for example `[UNTIL-1234](https://unz.atlassian.net/browse/UNTIL-1234)`. |
| Summary | What the PR does and why, in two to four sentences or bullets. |
| Changes | One bullet per meaningful change, naming the components, services or modules affected. |
| User Journey / Data Flow (optional) | A Mermaid diagram of the user journey or data flow, when it helps reviewers follow the change. Delete the section if it does not apply. |
| Acceptance Criteria Coverage | The ticket's acceptance criteria, ticked where this PR covers them. Write "N/A" for purely technical work. |
| Test Plan | What you ran and the result: commands, environment (INT/TEST), manual steps. A ticked box on its own is not evidence. |
| Risks / Rollout | Migrations, feature flags, breaking changes, how to roll back. Write "None" if there are none. |

### Pull request title

Write the title in the same format as a commit message: `type(JIRA-KEY): short description`, for example `feat(UNTIL-1234): retry failed order exports`. Without a ticket, leave out the scope, for example `chore: update code owners`.

The type is one of `feat`, `fix`, `perf`, `chore`, `refactor`, `docs`, `test`, `ci`, `build`, `style` or `revert`, in lower case.

The type matters because a squash merge of a pull request with several commits uses the title as the commit message. Repositories that release with semantic-release read the type from that commit to decide whether to publish a version, and which one. A title without a type publishes nothing in those repositories, so the change is not deployed.

### Breaking changes

Do not mark a breaking change with `!` after the type, as in `feat!: drop the v1 endpoint`. The default semantic-release preset does not read the `!`, so it treats the commit as untyped and publishes nothing. Instead, add a footer that starts with `BREAKING CHANGE:` to the commit message, for example in the commit message box that GitHub shows when you squash and merge. semantic-release then publishes a major version.

This holds for the default preset. A repository that configures the `conventionalcommits` preset reads the `!`, and the check accepts it there.

### Using a different template in one repository

Add `.github/pull_request_template.md` to that repository. GitHub then uses it instead of this one. Use `##` headings for its sections, so tooling can tell them apart.

## Pull request check

[`.github/workflows/pr-description-check.yml`](.github/workflows/pr-description-check.yml) checks the title and description of a pull request. It runs on this repository's own pull requests, and in every repository where an organization ruleset requires it.

### Title

- In a repository that releases with semantic-release, a title without a type fails the check. A repository counts as one when its root has a `.releaserc` or `release.config.*` file, or its `package.json` mentions `semantic-release` or has a `release` key. In other repositories a missing type is a warning.
- GitHub's own `Revert "…"` titles pass.
- A title without a Jira key, such as `UNTIL-1234`, gets a warning, not a failure.

### Description

- The check uses the repository's own pull request template if it has one, in `.github/`, the root or `docs/`, whatever the case of the file name. Otherwise it uses the default template in this repository.
- Every `##` section of that template must be in the description, except the checklist and sections marked optional. Only `##` headings start a section, and headings inside code blocks are ignored.
- Text the template puts above its first `##` heading, outside HTML comments and headings, has to be filled in too, such as a `Jira:` line.
- A heading also counts when it shares a word with the template's heading, so `## Testing` satisfies `## Test Plan`. Each section of the description counts for one template heading only.
- Each of those sections must hold at least three letters or digits of your own. A link or a screenshot counts. HTML comments, everything after an unclosed `<!--`, lines copied unchanged from the template, checkbox markers and the lines that open and close a code block do not count, so ticking a template box on its own leaves the section empty. `None` and `N/A` are accepted.
- Across those sections there must be at least 40 letters or digits. Links do not count.

The check skips pull requests opened by bots, such as Dependabot, and merge queue runs. It also skips the description, with a warning, when the repository's template has no required `##` sections, or when the repository keeps several templates in a `PULL_REQUEST_TEMPLATE/` folder.

### Running the check again

GitHub runs the check when a pull request is opened or reopened, and when commits are pushed to it. Editing the title or description does not run it again. After you fix them, open the failed check and click **Re-run jobs**. The check always reads the current title and description.

Re-running needs write access to the repository. Without it, push a commit, or ask someone with write access to re-run the check.

## Changing these defaults

Open a pull request against this repository. A change here affects every repository in the organization, so describe the reason in the PR.

The check keeps its own copy of the default template. When you change `.github/PULL_REQUEST_TEMPLATE.md`, make the same change to the copy in `.github/workflows/pr-description-check.yml` in the same pull request. On this repository's own pull requests, the check fails when the two differ.
