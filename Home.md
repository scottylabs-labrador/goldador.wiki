Welcome to the Governance Wiki! This wiki helps members of the Labrador committee of the ScottyLabs organizations obtain the permissions they need to work in the Labrador organization.

<details>
<summary><h2>Prerequisites</h2></summary>
Create a <a href="https://idp.scottylabs.org/realms/labrador/account/account-security/linked-accounts" target="_blank">Keycloak account</a>
and link it to your GitHub account and Slack account.
</details>

<details>
<summary><h2>Setup</h2></summary>

1. [Fork](https://github.com/scottylabs-labrador/governance/fork) this repository.

1. Clone the forked repository to your local machine. Follow the [GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) for more details.

1. Install the recommended extensions to auto-format the files.

   - Use the Command Palette (Command+Shift+P) and search for "Extensions: Show Recommended Extensions" to show the recommended extensions.

   - See the "Installing recommended extensions" section in [this article](https://dev.to/askrishnapravin/recommend-vs-code-extensions-to-your-future-teammates-4gkb) for a
   GIF showing how to install recommended extensions.

   - See [VSCode Extensions documentation](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace#_recommended-extensions) for more details.

</details>

<details>
<summary><h2>Register yourself as a member</h2></summary>

Follow the [member schema documentation](https://github.com/scottylabs-labrador/governance/blob/main/docs/schemas/member.md)
to register yourself as a member.

### Permissions

Here is a list of permissions you will receive as a **Labrador member**:

- Contributor of [ScottyLabs Google Drive](https://drive.google.com/drive/folders/0AGTPPYnbmAAzUk9PVA)

- Member of [ScottyLabs Labrador GitHub organization](https://github.com/scottylabs-labrador)

</details>

<details>
<summary><h2>Join or create a team (you must choose one!)</h2></summary>

Follow the [team schema documentation](https://github.com/scottylabs-labrador/governance/blob/main/docs/schemas/team.md) if you are a team lead seeking to register your team.

Otherwise, add yourself as a member to the team you want to join in the `teams/` directory.

### Permissions

Here is a list of permissions you will receive as a **Labrador project team member**:

- Member of the corresponding Slack channel

- Access to project's local environment variables in [ScottyLabs Labrador secrets storage](https://github.com/scottylabs-labrador/wiki/wiki/Secret-Storage)

Here is a list of permissions you will receive as a **Labrador project team lead**:

- Access to all project environment variables in [ScottyLabs Labrador secrets storage](https://github.com/scottylabs-labrador/wiki/wiki/Secret-Storage)

</details>

<details>
<summary><h2>Submit a PR</h2></summary>

Commit your changes, push to your fork,
and open a PR to the `main` branch of this repository.

</details>

<details>
<summary><h2>PR Review Process</h2></summary>

### Request Reviewers

Reviewers will be automatically be requested according to
[CODEOWNERS file](https://github.com/scottylabs-labrador/governance/blob/main/.github/CODEOWNERS).

### CI Checks

A reviewer will approve the CI checks to run after verifying that the PR contains no malicious code.
All the CI checks need to pass before the PR can be merged. See
[Validator README](https://github.com/scottylabs-labrador/governance/tree/main/meta/validator) for more details
on how to run some of the validations locally to speed up the review process.

### Draft PR

The reviewer will convert the PR to a [draft PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#draft-pull-requests)
if it is not ready to be merged. The reviewer might also leave comments outlining required changes.
It is the member’s responsibility to address and resolve these comments before the PR can proceed.

It is the responsibility of the member to
[mark the PR as ready for review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review) once they have high confidence that the all the CI checks will pass.
Make sure that the branch is [update to date](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/keeping-your-pull-request-in-sync-with-the-base-branch#updating-your-pull-request-branch)
when marking the PR as ready for review. The reviewer will squash-merge the PR once it is ready, so the member may either rebase their branch or merge the base branch into it.

Marking the PR as ready for review will notify the reviewers so the member
don't have to ping them unless there is no response after a few days. This process may need to be repeated multiple times until the PR is ready to be merged.

### PR Merging

All PRs will be squash merged to maintain a clean and readable commit history. Examples of some typical commit messages:

- `feat(member): add Yuxiang to leadership team (#PR)`
- `feat(team): update description of leadership team (#PR)`

**Rationale**: a new member or new team joining ScottyLabs is a feature, not a chore!

**Note**: The pull request number (e.g. (#123)) will be automatically appended to the title when your PR is squash merged by the reviewer.
You don’t need to literally include (#PR) in your PR title...

</details>
