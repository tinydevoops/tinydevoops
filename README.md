# TinyDevOops: the code that runs in your AWS account

[TinyDevOops](https://tinydevoops.com) texts solo devs and small teams when their AWS spend spikes, says what caused it, and lets them stop the cause in one click.

**We can see your bill, but we can never touch your account.** This repository is how you check that. Everything TinyDevOops installs in your AWS account is here, in plain CloudFormation you can read before you click *Create stack*.

## The rules every template follows

1. **Read-only.** TinyDevOops never asks for permission to change, stop or delete your resources.
2. **You hold the off switch.** Anything that can stop a server lives in your account and runs only when *you* run it. It stops instances; it never terminates them.
3. **Pennies on your bill.** No ongoing Cost Explorer use (one read when you connect, about 1 cent) and no custom CloudWatch metrics.
4. **One delete removes everything.** Every resource is created by the stack and tagged `TinyDevOops`.

## What's here

| File | What it is | Status |
|---|---|---|
| [`templates/precheck.yaml`](templates/precheck.yaml) | Free pre-check: confirms AWS billing alerts are on | Live |
| [`templates/install.yaml`](templates/install.yaml) | The read-only monitoring role | Live |
| `templates/install.yaml` (update) | Schedule for the Linux script, added to the same stack | Coming soon |
| `scripts/top.sh` | Linux script, run by Systems Manager every 2 hours, that reports what's using your servers | Coming soon |
| `templates/shutdown-runbook.yaml` | Shutdown tool that only you can run | Coming soon |

## The pre-check, line by line

[`templates/precheck.yaml`](templates/precheck.yaml) creates **one IAM role** and nothing else.

**What it can do:** `cloudwatch:ListMetrics`. That lists metric *names* only, so TinyDevOops can see whether the `AWS/Billing` `EstimatedCharges` metric exists. That metric exists only when *Receive CloudWatch billing alerts* is turned on, which TinyDevOops needs.

**What it can't do:** read metric values, read your bill, see your resources, or change anything.

**Who can use it:** only one role in TinyDevOops' AWS account (`arn:aws:iam::481652369848:role/tinydevoops-precheck-lambda`), and only with the one-time external ID shown to you on [tinydevoops.com/precheck](https://tinydevoops.com/precheck). The external ID stops anyone else from using a role ARN they found.

**How to remove it:** delete the `TinyDevOopsPrecheck` stack in CloudFormation.

## The install, line by line

[`templates/install.yaml`](templates/install.yaml) creates **one IAM role** and nothing else. It also sends TinyDevOops one message when it's ready (see below).

| Permission | Why TinyDevOops needs it |
|---|---|
| `cloudwatch:GetMetricData`, `GetMetricStatistics`, `ListMetrics` | Your daily spend by service (the free `AWS/Billing` metric) and server CPU and network. These read metric **numbers** only; no logs or data. AWS doesn't let a policy limit these to certain metrics, so in principle the role can read any CloudWatch metric number in your account. |
| `ec2:DescribeRegions`, `DescribeInstances`, `DescribeInstanceStatus` | What's running, where, its type and tags, so a spike can be traced to the servers behind it. Instance user data is **not** included. |
| `ec2:DescribeVolumes`, `DescribeAddresses`, `DescribeNatGateways` | Things that cost money while doing nothing: unattached disks, unused IP addresses, NAT gateways. |
| `cloudtrail:LookupEvents` | Who launched an instance and when. This reads your free 90-day CloudTrail event history, which records management actions (who did what) across your account. |
| `ce:GetCostAndUsage` | Your past daily spend, read **once, when you connect**, so your spend chart starts with history instead of empty, and we can tell a spike from a normal day sooner (AWS keeps no billing-metric history from before billing alerts were on). Cost Explorer charges $0.01 per request: we make a single request, plus one more only if the first fails, and never use it again; daily checks use the free billing metric. IAM can't limit a permission to one use, so this is our promise, not a lock: every call shows in your CloudTrail event history as `GetCostAndUsage`. No other Cost Explorer action is allowed. |

**What it can't do:** start, stop, change or delete anything; read files in S3, databases, secrets or logs; create users or change permissions. We checked this with IAM's policy simulator: `ec2:StopInstances`, `ec2:TerminateInstances`, `ec2:RunInstances`, `iam:CreateUser` and `s3:GetObject` are all denied.

**Who can use it:** only one role in TinyDevOops' AWS account (`arn:aws:iam::481652369848:role/tinydevoops-monitor`), and only with the private external ID from your install link. The pre-check role is separate and can't be used for monitoring.

**It tells TinyDevOops when it's ready.** The stack also has one *custom resource* named `Connect`. It isn't a resource in your account and grants nothing: when the stack is created, updated or deleted, CloudFormation sends one message to TinyDevOops' SNS topic (`arn:aws:sns:us-east-1:481652369848:tinydevoops-connect`) containing the role's ARN, your private external ID and the stack's ID (which includes your account number). TinyDevOops tests the role and connects the account, so you don't copy the role ARN by hand, and records when you delete the stack. TinyDevOops always answers "success", even when the connect test fails, so a problem with your account never rolls back your stack. Only if TinyDevOops doesn't answer at all (an outage on our side) does CloudFormation give up after 2 minutes and roll the stack back; launch it again later. CloudFormation only sends this to a topic in the stack's own region, so it's skipped in any region other than us-east-1 (the region the install link uses); paste the `RoleArn` output on your account page instead.

**How to remove it:** delete the `TinyDevOops` stack in CloudFormation. Access ends immediately.

## Check you're installing this exact file

AWS's one-click launch link needs the template in S3, so tinydevoops.com serves the templates from a public S3 bucket. Those files are published from this repository. To confirm the two match:

```sh
for f in precheck install; do
  curl -s https://tinydevoops-templates-481652369848.s3.us-east-1.amazonaws.com/$f.yaml | sha256sum
  curl -s https://raw.githubusercontent.com/tinydevoops/tinydevoops/main/templates/$f.yaml | sha256sum
done
```

Each pair of hashes should be identical.

## Uninstall

Removing TinyDevOops from an AWS account takes one delete, and access ends immediately.

1. Open the [TinyDevOops stack in CloudFormation](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks?filteringText=TinyDevOops) (us-east-1), signed in to the account you want to disconnect.
2. Select **TinyDevOops** and click **Delete**, then confirm. If you ran the free pre-check, delete **TinyDevOopsPrecheck** the same way.

Or from the command line:

```sh
aws cloudformation delete-stack --stack-name TinyDevOops --region us-east-1
```

**What gets removed:** everything TinyDevOops created in your account, which is the one read-only role. CloudFormation also sends TinyDevOops one last message, so your account page shows the stack is gone. Nothing else was ever created, so nothing is left behind.

**What doesn't change:** your TinyDevOops account and plan. Deleting the stack stops monitoring that AWS account; to cancel your plan or delete your data, use your [account page](https://tinydevoops.com/account) or email support@tinydevoops.com.

## Feedback and security

Questions and ideas: open an issue. Found a way any template could do more than it says? Please report it privately; see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
