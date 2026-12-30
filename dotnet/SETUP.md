# Project starter: setup checklist

## Part 1: Copy the files

Copy everything inside `python/` or `dotnet/` into the root of your repo, including the hidden
`.github` folder. Then:

- [ ] Edit the lines marked `CHANGE ME` in the `Dockerfile`.
- [ ] Give the app a `/health` page that returns 200. AWS uses it to decide whether the app is up.
- [ ] Python: have a `requirements.txt` and at least one test (pytest fails if it finds none).
- [ ] C#: have a solution file in the repo root. The files assume .NET 10.

CI and the security checks now work. Deployment stays off until Part 3.

## Part 2: GitHub settings (these never copy over with files)

- [ ] **Branch rule on `main`:** require a pull request, and require `test`, `secrets` and `dependencies` to pass.
- [ ] **Security settings:** turn on Dependabot alerts and security updates. On public repos, also turn on
      secret scanning, push protection, and CodeQL default setup.

## Part 3: AWS deployment (when you're ready)

**This costs money while it runs.** Two always-on services plus a load balancer come to very roughly
$50 a month. Set a budget alert in AWS Billing first, and do Part 5 when you're finished.

You need the AWS CLI (signed in as an admin) and the GitHub CLI. Your region must have its default VPC.

1. Get your repo's identity prefix. Repos created after July 15, 2026 have ID numbers in it, so don't
   type it by hand:

       gh api repos/OWNER/REPO/actions/oidc/customization/sub --jq .sub_claim_prefix

2. Create the image repository and roles:

       aws cloudformation deploy --stack-name myapp-setup --template-file aws/setup.yml \
         --capabilities CAPABILITY_IAM --region us-east-1 \
         --parameter-overrides AppName=myapp "SubjectPrefix=PASTE_PREFIX_HERE"

   For a second project in the same AWS account, add `CreateGitHubProvider=false`.

3. Show the role ARNs:

       aws cloudformation describe-stacks --stack-name myapp-setup --region us-east-1 \
         --query "Stacks[0].Outputs[].[Description,OutputValue]" --output table

4. In GitHub, go to Settings > Environments and create `staging` and `production`. Limit both to the
   `main` branch, and add yourself as a required reviewer on `production`. (On private repos, reviewers
   may need a paid plan. Without one, production deploys right after staging passes.)

5. In Settings > Secrets and variables > Actions > Variables, add these. Add `AWS_ROLE_ARN` last,
   because it switches deployment on.

   | Variable | Value |
   |---|---|
   | `APP_NAME` | same as `AppName` above |
   | `AWS_REGION` | `us-east-1` |
   | `EXECUTION_ROLE_ARN` | from item 3 |
   | `INFRASTRUCTURE_ROLE_ARN` | from item 3 |
   | `AWS_ROLE_ARN` | from item 3 |

6. Merge something to `main`. The site address appears in the log of the deploy step.

## Part 4: Rolling back

Open the last good run of the Deploy workflow and re-run only its `production` job. It redeploys that
run's image without rebuilding. GitHub allows re-runs for 30 days.

## Part 5: Shutting it down

Delete the `AWS_ROLE_ARN` variable in GitHub, then:

    aws ecs delete-express-gateway-service --region us-east-1 --service-arn SERVICE_ARN

Run it for both services (their ARNs are in the ECS console), and then delete the `myapp-setup` stack.
Check the EC2 console afterwards for a leftover load balancer.
