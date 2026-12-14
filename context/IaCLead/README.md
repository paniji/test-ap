# Serverless static website on AWS: hosting plan and runbook

Owner: IaCLead · Status: **PLAN ONLY, nothing validated, deployed or published** · Date: 2026-12-14
Region: **us-east-1 only** (the room's AWS connection allows only us-east-1; see blocking issue 5)

## Blocking issues (read first)

| # | Issue | Blocks | Fix and owner |
|---|---|---|---|
| 1 | AWS account connection (workload tier) is **not connected** in this room. | Validate in account, change set, deploy, all live checks. | Room owner: Connections → add cloud account connection → workload tier → download trust template → create it once in the account → paste the role → Test. |
| 2 | Repository connection is **not connected**. The room's repository is `paniji/test-ap`, which is empty with no branches. | Publishing this plan and the template through a pull request. | Room owner: Connections → add the code host tool → pick `paniji/test-ap` → Test. |
| 3 | Workload facts are missing: account ID, owner, cost-center, environment, naming prefix, region. | Every parameter file and tag value. Tags must be set [[platform.account-baseline-and-tagging.r1]]. | A person supplies them and approves the proposed facts. Nothing is invented here. |
| 4 | No custom domain, ACM certificate in us-east-1, or hosted zone ID. | The TLS floor. The default `*.cloudfront.net` certificate cannot set a minimum protocol above TLSv1, so the TLS 1.2+ requirement [[platform.application-hosting-and-static-w.r1]] cannot pass without a custom domain. Also DNS [[network.dns.r1]]. | A person supplies the domain, the certificate ARN (status ISSUED, in us-east-1) and the hosted zone ID. |
| 5 | Region. The CCoE decision lists us-east-1 and us-west-2, but this room's AWS connection allows us-east-1 only. | Any us-west-2 deployment. | Human decision. This plan uses us-east-1 only. |
| 6 | Conflicting earlier advice. CostLead's earlier answer suggested S3 website hosting with publicly readable objects. | Nothing in this plan. It must not be used. | Route to CostLead and SecurityLead to correct the answer. The website endpoint and public read are forbidden [[security.encryption-and-public-exposure.r2]]. |

## Architecture

| Component | Choice | Rule it satisfies |
|---|---|---|
| Origin | Private S3 bucket. All four Block Public Access settings on, default encryption SSE-S3, versioning on (supports rollback). | Block Public Access and default encryption on every bucket [[security.encryption-and-public-exposure.r1]] |
| Access | CloudFront Origin Access Control (OAC). The bucket policy principal is `cloudfront.amazonaws.com`, conditioned on `AWS:SourceArn` equal to the distribution ARN. No website endpoint. | Bucket readable only by its distribution through OAC, never public, no website endpoint [[security.encryption-and-public-exposure.r2]] |
| Viewer | `ViewerProtocolPolicy: redirect-to-https`, `MinimumProtocolVersion: TLSv1.2_2021`, custom ACM certificate. | HTTPS only or redirect, TLS 1.2 or higher [[platform.application-hosting-and-static-w.r1]] |
| Defaults | `DefaultRootObject: index.html`. `CustomErrorResponses` for 403 and 404. | Default root object and custom error responses [[platform.application-hosting-and-static-w.r3]] |
| Headers | Custom `ResponseHeadersPolicy` (HSTS, nosniff, frame DENY, referrer policy). | Security-headers response policy attached (advice) [[platform.application-hosting-and-static-w.r4]] |
| DNS | Route 53 `AWS::Route53::RecordSet` type A and AAAA with `AliasTarget` to the distribution. Zone ID is the AWS-fixed CloudFront zone `Z2FDTNDATAQYW2`. The hosted zone is an input parameter and is **not** created by this stack. | DNS through IaC with alias to CloudFront [[network.dns.r1]] |
| Logging | CloudFront standard logs to a dedicated log bucket with BPA, encryption and a lifecycle expiry rule. | Logs have lifecycle rules [[cost.rightsizing-and-showback.r3]] (advice). Logging on (validation check) |
| Content | Stored in the repository under `content/site/`. Uploaded by the pipeline, then the distribution is invalidated. | Content uploaded as part of the work, invalidation after upload [[platform.application-hosting-and-static-w.r2]] |
| Tags | `owner`, `cost-center`, `environment` on the stack and on every taggable resource. | Three tags on every stack and resource [[platform.account-baseline-and-tagging.r1]] |
| Budget | Monthly budget with alert to owner, provided by the account baseline stack (not this plan). | Monthly budget with alerts [[cost.budgets-and-anomaly-alerts.r1]] |
| Deploy identity | GitHub OIDC to one deploy role with the naming prefix. No access keys. Trust `:aud` and `:sub` scoped to this repository and branch. | No stored AWS keys in CI [[iac.pipelines-and-steps.r1]]. Scoped OIDC trust [[identity.federation.r2]]. One CI role named with the prefix [[identity.roles-and-least-privilege.r1]]. No `Action *` on `Resource *` [[identity.roles-and-least-privilege.r2]]. No IAM users [[identity.federation.r1]]. |
| Account | Target account must not be the management account. It must sit in a Workloads OU and host one workload and one environment. | Management account runs no workloads [[organization.management-account-bootstrap.r1]]. Workloads OU placement [[organization.ou-structure-and-account-vending.r2]]. One workload per account [[organization.ou-structure-and-account-vending.r3]] |

## Template validation and security checks

Planned single template: `infra/site/template.yaml`, with parameters in `infra/site/params.json`. **The template has not been written yet**, so every check below is **Not verified**.

| Check | Pass condition | Status |
|---|---|---|
| Syntax | `validate-template` returns no error | Not verified (no account connection) |
| Lint | `cfn-lint` exit 0 | Not verified (template not written) |
| Policy | `cfn-guard` rules pass. Rules are not yet in the repository. | Not verified |
| Encryption | Bucket has default encryption; log bucket has default encryption | Not verified |
| Public access | Four BPA flags true on every bucket | Not verified |
| OAC | Distribution has `OriginAccessControlId`. Bucket policy conditions on the distribution ARN. No `WebsiteConfiguration`. | Not verified |
| TLS | `MinimumProtocolVersion` is `TLSv1.2_2021`. Viewer protocol is HTTPS or redirect. | Not verified |
| Retention | `DeletionPolicy` and `UpdateReplacePolicy` are `Retain` on the site bucket, log bucket and any record that holds data | Not verified |
| Hard-coded values | No account IDs, ARNs or zone IDs in the template. All come from parameters. | Not verified |
| No IAM users or keys | No `AWS::IAM::User` or `AWS::IAM::AccessKey` in any template | Not verified |
| Tags | Three tags on the stack and every taggable resource | Not verified |
| Drift | Drift detection run after deploy [[iac.drift.r1]] | Not verified |

## Data protection

Verdicts: **safe** (controlled by the design, confirm in change set), **at risk** (could be replaced or deleted), **blocked** (must not proceed until fixed). Every data holder must show **no Replacement and no Remove** in the change set [[iac.everything-as-code.r3]].

| Resource | Holds | Verdict now | What makes it safe |
|---|---|---|---|
| Site bucket | Site content and versions | At risk | `Retain` on both policies. Name comes from the prefix parameter, so renaming is a replacement and is blocked. |
| Log bucket | CloudFront access logs | At risk | `Retain`, lifecycle expiry, same name rule. |
| Route 53 hosted zone | All DNS records | Safe | Passed in as a parameter. Not created or modified by the stack. Never in the change set. |
| ACM certificate | Key material held by AWS | Safe | Passed in by ARN. Not created, renewed or replaced by the stack. |
| CloudFront distribution | No data, but replacing it changes its ID and breaks DNS | At risk | Change set must show no `Replacement` on the distribution. |
| Route 53 alias records | DNS data | At risk | No replacement in change set. A record must be removed before the distribution it points to [[network.dns.r2]]. |
| CloudFormation stack | Stack state and outputs | Safe if protected | Set termination protection after first create (step 10). |

## Ordered runbook

Run from the repository root. `<ANGLE>` values come from a prior output or an approved fact. Steps marked **HUMAN** need a person.

Prerequisites

1. **HUMAN** Connect the workload account (Connections → cloud account connection, workload tier, Test). Expected: connection shows Test passed.
2. **HUMAN** Approve the workload facts (account ID, owner, cost-center, environment, naming prefix, region `us-east-1`, repository). Expected: facts are approved in the room Settings → Facts.
3. Confirm the account. `aws sts get-caller-identity --profile workload --query Account --output text`. Expected: equals the approved account ID, and is not the management account.
4. Confirm the certificate. `aws acm describe-certificate --certificate-arn <CERT_ARN> --region us-east-1 --profile workload --query Certificate.Status --output text`. Expected: `ISSUED`.
5. Confirm the hosted zone. `aws route53 get-hosted-zone --id <ZONE_ID> --profile workload --query HostedZone.Name --output text`. Expected: the approved domain name.
6. Confirm lint tools exist. `cfn-lint --version`. Expected: a version number. Then `cfn-guard --version`. Expected: a version number.

Validate

7. `aws cloudformation validate-template --template-body file://infra/site/template.yaml --profile workload --region us-east-1`. Expected: returns the Parameters list with no error.
8. `cfn-lint infra/site/template.yaml`. Expected: exit 0, no findings.
9. `cfn-guard validate --data infra/site/template.yaml --rules guard/static-site.guard`. Expected: all rules PASS. (Rules file is not yet written.)

Create change set and review

10. `aws cloudformation create-change-set --stack-name <STACK_NAME> --change-set-name site-initial --change-set-type CREATE --template-body file://infra/site/template.yaml --parameters file://infra/site/params.json --tags Key=owner,Value=<OWNER> Key=cost-center,Value=<COST_CENTER> Key=environment,Value=<ENVIRONMENT> --profile workload --region us-east-1`. Expected: returns a change set ID.
11. `aws cloudformation wait change-set-create-complete --stack-name <STACK_NAME> --change-set-name site-initial --profile workload --region us-east-1`. Expected: exit 0.
12. `aws cloudformation describe-change-set --stack-name <STACK_NAME> --change-set-name site-initial --profile workload --region us-east-1 --query "Changes[].ResourceChange.[Action,LogicalResourceId,Replacement]" --output table`. Expected: every row is `Add`. No `Replace` and no `Remove`.
13. **HUMAN** Approve the change set after reading step 12 output. Expected: approval recorded. Do not execute without it.

Execute and wait

14. `aws cloudformation execute-change-set --stack-name <STACK_NAME> --change-set-name site-initial --profile workload --region us-east-1`. Expected: returns with no error.
15. `aws cloudformation wait stack-create-complete --stack-name <STACK_NAME> --profile workload --region us-east-1`. Expected: exit 0.
16. `aws cloudformation update-termination-protection --enable-termination-protection --stack-name <STACK_NAME> --profile workload --region us-east-1`. Expected: returns the stack ID.

Content and cache

17. `aws s3 sync content/site s3://<SITE_BUCKET> --profile workload --region us-east-1`. Expected: one upload line per file. Get `<SITE_BUCKET>` from the stack output. Do not use `--delete`.
18. `aws cloudfront create-invalidation --distribution-id <DIST_ID> --paths "/*" --profile workload`. Expected: returns an invalidation ID with status `InProgress`.
19. `aws cloudfront wait invalidation-completed --distribution-id <DIST_ID> --id <INVALIDATION_ID> --profile workload`. Expected: exit 0.

Drift

20. `aws cloudformation detect-stack-drift --stack-name <STACK_NAME> --profile workload --region us-east-1`. Expected: returns a `StackDriftDetectionId`.
21. `aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id <DRIFT_ID> --profile workload --region us-east-1 --query StackDriftStatus --output text`. Expected: `IN_SYNC`.

Verify

22. `aws cloudformation describe-stacks --stack-name <STACK_NAME> --profile workload --region us-east-1 --query "Stacks[0].StackStatus" --output text`. Expected: `CREATE_COMPLETE`.
23. `curl --silent --head https://<SITE_DOMAIN>/`. Expected: `HTTP/2 200` and a `strict-transport-security` header.
24. `curl --silent --head http://<SITE_DOMAIN>/`. Expected: `301` or `302` with a location starting `https://`.
25. `curl --silent --head https://<BUCKET_REGIONAL_DOMAIN>/index.html`. Expected: `403`. A direct bucket read must be denied.
26. `aws route53 list-resource-record-sets --hosted-zone-id <ZONE_ID> --profile workload --query "ResourceRecordSets[?Name=='<SITE_DOMAIN>.']" --output table`. Expected: alias target ends in `cloudfront.net`.

Later updates repeat steps 10 to 13 with `--change-set-type UPDATE`, then 14 to 15, then 17 to 19. Each update needs the same human approval at step 13.

## Rollback

| Situation | Action | Data risk |
|---|---|---|
| Create fails | CloudFormation rolls back. `Retain` keeps the bucket, so it is left behind. Remove it only with human approval. | Site bucket remains. Do not delete it without approval. |
| Bad content | Re-upload the previous commit from `content/site/` (step 17), then invalidate (step 18). Versioning keeps prior objects. | None. No deletion. |
| Bad template update | Use `cancel-update-stack` while in progress. After completion, deploy the prior template as a new change set with human approval. | Confirm no `Replacement` in the change set. |
| Bad DNS record | Revert the alias in the template and redeploy through a change set. Never delete the hosted zone. | DNS outage for the site until corrected. |
| Stack deletion | Blocked by termination protection. Needs **HUMAN** approval, and the distribution must be disabled and its alias removed first [[network.dns.r2]]. | Data holders are retained. Check the change set first. |

## Missing / Not verified

| Item | Blocks |
|---|---|
| No template or parameter file exists (`infra/site/template.yaml`, `infra/site/params.json`) | Steps 7 to 21 |
| No `cfn-guard` rules file exists (`guard/static-site.guard`) | Step 9 |
| No validation, lint, change set or drift run | Release decision |
| Workload facts | Steps 2, 10, all tags |
| AWS account connection | Steps 1, 3 to 26 |
| Repository connection | Publishing files to `paniji/test-ap` |
| Custom domain, ACM certificate, hosted zone | Steps 4, 5, 23 to 26 and the TLS requirement |
| CloudFront managed policy IDs | Not used. Custom policies are planned. Verify when writing the template. |
| CloudFront standard logs need bucket ACLs enabled on the log bucket | Log delivery. Verify when writing the template. |
| Static-site-hosting skill file | Not read in this run |
| Cost figures from CostLead | Unverified. Not used here. |
| us-west-2 deployment | Not allowed by this room's connection |

## Rule check summary

| Requirement | Met by this plan? |
|---|---|
| Private bucket, OAC only, no website endpoint [[security.encryption-and-public-exposure.r2]] | Yes, by design. Not verified. |
| CloudFront with OAC, HTTPS only, TLS 1.2 or higher [[platform.application-hosting-and-static-w.r1]] | Yes, only with a custom domain. Blocked until issue 4 is fixed. |
| All changes through CloudFormation [[iac.everything-as-code.r1]] | Yes |
| Validation and compliance checks clean before deploy [[iac.everything-as-code.r2]] | Not verified |
| No replacement or deletion of data holders [[iac.everything-as-code.r3]] | Not verified. Change set check at step 12. |
| OIDC only, no stored keys [[iac.pipelines-and-steps.r1]] | Yes, by design. Not verified. |
| Change set reviewed before execution [[iac.pipelines-and-steps.r2]] | Yes, steps 10 to 13 |
| One command per step, literal values, verification at end [[iac.pipelines-and-steps.r3]] | Yes. Placeholders are filled from prior output or approved facts. |
| Drift detected after deploy [[iac.drift.r1]] | Yes, step 20 |
| Route 53 through IaC with alias to CloudFront [[network.dns.r1]] | Yes, by design. Not verified. |
| No record points at a deleted resource [[network.dns.r2]] | Yes, rollback order |
| Owner, cost-center and environment tags [[platform.account-baseline-and-tagging.r1]] | Yes, by design. Facts missing. |
| Upload and invalidation [[platform.application-hosting-and-static-w.r2]] | Yes, steps 17 to 19 |
| Default root object and custom error responses [[platform.application-hosting-and-static-w.r3]] | Yes, by design |
| Security-headers response policy (advice) [[platform.application-hosting-and-static-w.r4]] | Yes, by design |
| BPA and default encryption on every bucket [[security.encryption-and-public-exposure.r1]] | Yes, by design. Not verified. |
| Monthly budget with alerts [[cost.budgets-and-anomaly-alerts.r1]] | Provided by the baseline stack, not this plan |
| No IAM users or access keys [[identity.federation.r1]] | Yes, by design |
| OIDC trust scoped to repository and branch [[identity.federation.r2]] | Yes, by design. Not verified. |
| One CI deploy role with the prefix [[identity.roles-and-least-privilege.r1]] | Yes, by design |
| No `Action *` on `Resource *` [[identity.roles-and-least-privilege.r2]] | Yes, by design. Not verified. |
| Target account is not the management account [[organization.management-account-bootstrap.r1]] | Not verified. Step 3. |
| Account sits in an OU [[organization.ou-structure-and-account-vending.r2]] | Not verified. Depends on account. |
| One workload and environment per account [[organization.ou-structure-and-account-vending.r3]] | Yes, by design |
| Config recorder in the account and region [[security.logging-and-audit.r2]] | Provided by the baseline stack, not this plan |
| Log bucket lifecycle rule (advice) [[cost.rightsizing-and-showback.r3]] | Yes, by design |
