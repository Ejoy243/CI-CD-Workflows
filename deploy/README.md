# Deployment targets

Each folder here is one way to deploy. The `dotnet` and `python` starters work with any of them.
To use one, copy its contents into a folder called `deploy/` in your repo.

| Target | What it uses |
|---|---|
| [`aws`](aws/SETUP.md) | Docker image in ECR, running on ECS Express Mode |

## Adding another target

Make a folder next to `aws/` with these two actions. `deploy.yml` only knows about these inputs
and outputs, so the starters don't need to change.

**`publish/action.yml`** builds the app and stores it somewhere. Runs once per deploy.

| | Name | Meaning |
|---|---|---|
| Input | `config` | All GitHub variables as JSON. Read one with `fromJSON(inputs.config).NAME` |
| Output | `version` | Anything that lets `release` find this exact build, such as an image digest |

**`release/action.yml`** puts that build live. Runs once for staging and once for production.

| | Name | Meaning |
|---|---|---|
| Input | `config` | Same as above |
| Input | `environment` | `staging` or `production` |
| Input | `version` | The output from `publish` |
| Input | `app-env` | Environment variables for the app, as a JSON object like `{"KEY": "value"}` |
| Output | `url` | Address of the site, starting with `https://` and with no slash at the end |

The app listens on port 8080 and answers `/health`. After each release, `deploy.yml` checks `url` + `/health`.

Two things may still need a small edit in `deploy.yml`:

- **Stored secrets.** Actions can't read GitHub secrets themselves. If a target can't log in with
  `id-token` like AWS does, add an input for the secret and pass it in from `deploy.yml`.
- **Extra permissions.** For example, pushing to GitHub's own image registry needs `packages: write`.
