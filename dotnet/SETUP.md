# Project starter: setup checklist

## Part 1: Copy the files

Copy everything inside `python/` or `dotnet/` into the root of your repo, including the hidden
`.github` folder. Then:

- [ ] Edit the lines marked `CHANGE ME` in the `Dockerfile`.
- [ ] Give the app a `/health` page that returns 200. Deployment uses it to check that the app is up.
- [ ] Python: have a `requirements.txt` and at least one test (pytest fails if it finds none).
- [ ] C#: have a solution file in the repo root. The files assume .NET 10.

CI and the security checks now work. Deployment stays off until Part 3.

## Part 2: GitHub settings (these never copy over with files)

- [ ] **Branch rule on `main`:** require a pull request, and require `test`, `secrets` and `dependencies` to pass.
- [ ] **Security settings:** turn on Dependabot alerts and security updates. On public repos, also turn on
      secret scanning, push protection, and CodeQL default setup.

## Part 3: Deployment (when you're ready)

The workflow in `.github/workflows/deploy.yml` builds once, releases to staging, checks the site, and then
does the same for production. Where the app runs is up to the `deploy/` folder.

1. Pick a target from the starter's `deploy/` folder (for example `deploy/aws/`) and copy its **contents**
   into a folder called `deploy/` in your repo. You should end up with `deploy/publish/action.yml` and
   `deploy/release/action.yml`. To deploy some other way, see `deploy/README.md` in the starter.

2. In GitHub, go to Settings > Environments and create `staging` and `production`. Limit both to the
   `main` branch, and add yourself as a required reviewer on `production`. (On private repos, reviewers
   may need a paid plan. Without one, production deploys right after staging passes.)

3. Follow the target's own `SETUP.md` (now at `deploy/SETUP.md` in your repo).

4. Last, in Settings > Secrets and variables > Actions > Variables, set `DEPLOY_ENABLED` to `true`.
   This switches deployment on.

5. Merge something to `main` that isn't only documentation. The site address appears in the log of the
   "Check the live site" step.

## Part 4: Rolling back

Open the last good run of the Deploy workflow and re-run only its `production` job. It releases that
run's build again without rebuilding. GitHub allows re-runs for 30 days.

## Part 5: Shutting it down

Delete the `DEPLOY_ENABLED` variable in GitHub, then follow the shutdown steps in `deploy/SETUP.md`.
