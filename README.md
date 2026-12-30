# CI/CD Workflows

Starter files for GitHub projects in .NET or Python. Copy a folder into your repo and you get tests,
security checks and automatic dependency updates on GitHub Actions. You can also turn on deployment to
staging and production.

The workflows aren't tied to a hosting provider. Everything specific to one lives in its own folder, so you
can change where your app runs without rewriting your pipeline.

> **Status:** the AWS deployment hasn't been run against a real account yet. Try it on a test project first.

## What you get

| | .NET | Python |
|---|---|---|
| **Version** | .NET 10 | Python 3.13 |
| **Checks on every pull request** | Formatting, build, `dotnet test` | `ruff` linting and formatting, `pytest` |
| **Vulnerable dependency scan** | NuGet audit, fails on high or critical | `pip-audit`, fails on any known issue |
| **Leaked secret scan** | Gitleaks | Gitleaks |
| **Dependency updates** | Dependabot | Dependabot |
| **Dockerfile** | ASP.NET Core | FastAPI, with notes for Flask |

The security scans run on pull requests and every Monday.

## Getting started

1. Copy everything inside [`dotnet/`](dotnet) or [`python/`](python) into the root of your repo, including the
   hidden `.github` folder.
2. Work through the `SETUP.md` that came with it ([.NET](dotnet/SETUP.md), [Python](python/SETUP.md)). It covers
   the few lines to edit and the GitHub settings to change.
3. Open a pull request. The checks run on their own.

You can stop there if you only want the checks. Deployment stays off until you turn it on.

## Deployment

Once it's on, each merge to `main` that changes more than documentation goes through these steps:

```mermaid
flowchart LR
  A[Run tests] --> B[Build once] --> C[Release to staging] --> D[Check the site] --> E[Release to production] --> F[Check the site]
```

Production gets the same build that passed on staging. You can also have GitHub wait for your approval before
the production release.

To set it up, choose a target from [`deploy/`](deploy) and copy its contents into a `deploy/` folder in your repo.
Part 3 of your `SETUP.md` has the full steps.

| Target | What it uses |
|---|---|
| [AWS](deploy/aws/SETUP.md) | Docker image in ECR, running on ECS Express Mode. **Costs money while it runs.** |

### Using a different host

A target is a folder with two GitHub actions: `publish` builds and stores the app, and `release` puts it live.
Write those two for your host and either starter can use them, usually with no changes to the workflows. See the
[deployment guide](deploy/README.md) for what each action needs.

## What's in this repo

```
dotnet/    starter for .NET projects
python/    starter for Python projects
deploy/    deployment targets that work with either starter
  aws/
```
