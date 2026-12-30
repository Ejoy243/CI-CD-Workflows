# Deploying to AWS

**This costs money while it runs.** Two always-on services plus a load balancer come to very roughly
$50 a month. Set a budget alert in AWS Billing first, and follow "Shutting it down" when you're finished.

You need the AWS CLI (signed in as an admin) and the GitHub CLI. Your region must have its default VPC.
Do Parts 1 to 3 of the starter's `SETUP.md` first. The commands below run from the root of your repo.

## Setting it up

1. Get your repo's identity prefix. Repos created after July 15, 2026 have ID numbers in it, so don't
   type it by hand:

       gh api repos/OWNER/REPO/actions/oidc/customization/sub --jq .sub_claim_prefix

2. Create the image repository and roles:

       aws cloudformation deploy --stack-name myapp-setup --template-file deploy/setup.yml \
         --capabilities CAPABILITY_IAM --region us-east-1 \
         --parameter-overrides AppName=myapp "SubjectPrefix=PASTE_PREFIX_HERE"

   For a second project in the same AWS account, add `CreateGitHubProvider=false`.

3. Show the role ARNs:

       aws cloudformation describe-stacks --stack-name myapp-setup --region us-east-1 \
         --query "Stacks[0].Outputs[].[Description,OutputValue]" --output table

4. In GitHub, go to Settings > Secrets and variables > Actions > Variables and add these:

   | Variable | Value |
   |---|---|
   | `APP_NAME` | same as `AppName` above |
   | `AWS_REGION` | `us-east-1` |
   | `EXECUTION_ROLE_ARN` | from item 3 |
   | `INFRASTRUCTURE_ROLE_ARN` | from item 3 |
   | `AWS_ROLE_ARN` | from item 3 |

5. Go back to the starter's `SETUP.md` and turn deployment on.

## Shutting it down

Delete the `DEPLOY_ENABLED` variable in GitHub, then:

    aws ecs delete-express-gateway-service --region us-east-1 --service-arn SERVICE_ARN

Run it for both services (their ARNs are in the ECS console), and then delete the `myapp-setup` stack.
Check the EC2 console afterwards for a leftover load balancer.
