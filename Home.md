Welcome to the Goldador Wiki. This page explains how to register or update your
Labrador membership record, what checks your pull request needs to pass, and how
the review process works.

For a role-by-role explanation of the access you receive, see the
[Goldador permission guide](https://scottylabs-labrador.github.io/goldador/).

<details>
<summary><h2>Prerequisites</h2></summary>

- Create a [Keycloak account](https://idp.scottylabs.org/realms/labrador/account/account-security/linked-accounts).

- Link that Keycloak account to your GitHub account and Slack account.

- Make sure you can open a pull request directly in the
  [Goldador repository](https://github.com/scottylabs-labrador/goldador).

</details>

<details>
<summary><h2>Local Setup</h2></summary>

1. Clone the [Goldador repository](https://github.com/scottylabs-labrador/goldador)
   to your local machine.

1. Install the recommended editor extensions so TOML files are formatted and
   checked while you edit.

   - In VS Code or Cursor, open the Command Palette and run
     `Extensions: Show Recommended Extensions`.

   - Install the recommended extensions shown for this repository.

</details>

<details>
<summary><h2>Register as a Member</h2></summary>

1. Create a new TOML file in `members/`.

1. Name the file with your GitHub username, such as
   `members/your-github-username.toml`.

1. Fill in the required member fields. Use the
   [member schema documentation](https://github.com/scottylabs-labrador/goldador/blob/main/docs/schemas/member.md)
   for the exact format.

</details>

<details>
<summary><h2>Join or Create a Team</h2></summary>

You must choose one team change per pull request.

If you are joining an existing team:

1. Open that team's TOML file in `teams/`.

1. Add yourself to the current membership record.

If you are creating or updating a team as a team lead:

1. Create or edit the team's TOML file in `teams/`.

1. Follow the
   [team schema documentation](https://github.com/scottylabs-labrador/goldador/blob/main/docs/schemas/team.md)
   for the required fields and membership format.

</details>

<details>
<summary><h2>Validation Checklist</h2></summary>

Your pull request needs to pass these checks before it can be merged:

- Member filenames must be valid GitHub usernames.

- The `andrew-id` field must match a Keycloak user.

- The Keycloak user must be linked to GitHub and Slack.

- The linked GitHub username must match the member filename.

- Every team lead must also be listed as a team member.

- Every team member must already have a file in `members/`.

- Every team repository must exist in the
  [ScottyLabs-Labrador GitHub organization](https://github.com/ScottyLabs-Labrador).

- A pull request adding a new member must be submitted by that member.

- When adding a new team, all team members must already exist in `members/`,
  and the team creator must be a lead in the newest membership record.

- A membership or team registration pull request may change only one file in
  `members/` or `teams/`.

- TOML formatting and schema checks must pass.

See the
[Validator README](https://github.com/scottylabs-labrador/goldador/tree/main/meta/validator)
for more detail on the checks and how to run local validation.

</details>

<details>
<summary><h2>Submit a Pull Request</h2></summary>

1. Commit your changes.

1. Push your branch.

1. Open a pull request to the `main` branch of
   [Goldador](https://github.com/scottylabs-labrador/goldador).

</details>

<details>
<summary><h2>Review Process</h2></summary>

### Request Reviewers

Reviewers are requested automatically from the
[CODEOWNERS file](https://github.com/scottylabs-labrador/goldador/blob/main/.github/CODEOWNERS).

### CI Checks

A reviewer will approve CI to run after checking that the pull request contains
only the expected registration changes. All required checks must pass before the
pull request can be merged.

### Draft Pull Requests

If the pull request is not ready, a reviewer may convert it to a
[draft pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
or leave comments with requested changes.

Address the comments, make sure the branch is
[up to date](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/keeping-your-pull-request-in-sync-with-the-base-branch),
and then
[mark the pull request as ready for review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/changing-the-stage-of-a-pull-request)
when you are confident the checks will pass.

### Merging

Ready pull requests are squash merged. Typical pull request titles look like:

- `feat(member): add Yuxiang to leadership team`
- `feat(team): update description of leadership team`

A new member or team registration is considered a feature because it changes who
belongs to Labrador or how a Labrador team is represented.

</details>
