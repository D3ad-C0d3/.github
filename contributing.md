# Contributing to D3ad-C0d3 projects

Thanks for contributing. We use personal GitHub accounts and pull requests so each person's work stays attributed to them and can be reviewed before it reaches the project's default branch.

## Before you start

To contribute to a project, you must:

- Have your own GitHub account.
- Be a member of the **D3ad-C0d3** organization.
- Be a member of the **d3ad_c0de** team.
- Read that repository's README and any project-specific contribution or safety instructions.

Ask an organization owner or team maintainer to invite you if you are not yet a member. Do not use someone else's account or credentials.

## Contribution workflow

### 1. Clone the project

Replace `REPOSITORY-NAME` with the repository you are contributing to:

```bash
gh repo clone D3ad-C0d3/REPOSITORY-NAME
cd REPOSITORY-NAME
```

If you already cloned it, enter its directory and get the latest default branch before starting:

```bash
git switch main
git pull
```

Some repositories may use a different default branch. Check the repository page or ask a maintainer if it is not `main`.

### 2. Create a branch

Create a new branch for your change. Use a short, descriptive name with lowercase words separated by hyphens:

```bash
git switch -c add-port-scan-output
```

Examples:

- `fix-packet-parser`
- `docs-lab-setup`
- `add-yara-rule-tests`

Do not make project changes directly on `main` and do not push your work to `main`.

### 3. Make and review your changes

Make a focused change. Read the repository's instructions and run the checks it documents, if available. Before committing, review what will be included:

```bash
git status
git diff
```

Do not include secrets, private data, credentials, live malware samples, or files outside the project's authorized scope. For security tools and research, document the authorized and isolated test setup.

### 4. Stage and commit

Stage only the files that belong in your change. Prefer naming the files instead of staging everything blindly:

```bash
git add path/to/file path/to/another-file
```

Write a short commit subject in imperative mood, followed by a blank line and a description explaining what changed and why. Keep the subject under 72 characters when practical. Use this format:

```text
<type>: <short imperative summary>

<Describe what changed, why it is useful, and any relevant context.>
```

Suggested types:

- `feat`: add a capability
- `fix`: correct a bug
- `docs`: documentation-only changes
- `test`: add or improve tests
- `refactor`: restructure code without changing behavior
- `chore`: maintenance work

Example:

```text
feat: add CSV output to the port scanner

Add a CSV formatter so authorized lab scans can be saved and reviewed.
Keep the existing text output as the default.
```

Commit with an editor so you can enter both the subject and description:

```bash
git commit
```

Your configured Git editor will open. Save and close it to finish the commit. Alternatively, pass a multi-line message with `git commit -m`, using one `-m` for the subject and another for the description:

```bash
git commit -m "feat: add CSV output to the port scanner" \
  -m "Add a CSV formatter so authorized lab scans can be saved and reviewed."
```

### 5. Push your branch

Push the branch you created, not `main`:

```bash
git push -u origin add-port-scan-output
```

Replace `add-port-scan-output` with your branch name. The `-u` option links your local branch to the remote branch, so later updates can usually be pushed with `git push`.

### 6. Open a pull request

Open a pull request from your branch into the repository's default branch. You can use GitHub's link printed after the push, or run:

```bash
gh pr create
```

In the pull request, explain:

- What the change does and why it is needed.
- How you tested it, or why testing was not possible.
- Any security, safety, or compatibility considerations.
- Related issue numbers, if applicable.

Request a review from a project maintainer or teammate. Respond to review feedback by adding commits to the same branch and pushing them. Do not merge your own pull request unless the project maintainers have explicitly assigned you that responsibility.

## Attribution and collaboration

Use your own GitHub account and make commits under your own Git identity. Do not commit on behalf of another person. Credit substantial contributions in the project's documentation where appropriate, especially research, design, testing, and analysis that may not appear as code commits.

## Project-specific rules

A repository may add stricter instructions in its README or other contribution documents. Follow those instructions as well as this guide. If the workflow or default branch is unclear, ask the repository maintainers before pushing.

