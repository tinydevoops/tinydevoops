# TinyDevOops: the code that runs in your AWS account

[TinyDevOops](https://tinydevoops.com) texts solo devs and small teams when their AWS spend spikes, says what caused it, and lets them stop the cause in one click.

**We can see your bill, but we can never touch your account.** This repository is how you check that. Everything TinyDevOops installs in your AWS account is here, in plain CloudFormation you can read before you click *Create stack*.

## The rules every template follows

1. **Read-only.** TinyDevOops never asks for permission to change, stop or delete your resources.
2. **You hold the off switch.** Anything that can stop a server lives in your account and runs only when *you* run it. It stops instances; it never terminates them.
3. **Pennies on your bill.** No Cost Explorer calls and no custom CloudWatch metrics.
4. **One delete removes everything.** Every resource is created by the stack and tagged `TinyDevOops`.

## What's here

| File | What it is | Status |
|---|---|---|
| [`templates/precheck.yaml`](templates/precheck.yaml) | Free pre-check: confirms AWS billing alerts are on | Live |
| `templates/install.yaml` | The read-only monitoring role and the script schedule | Coming soon |
| `scripts/top.sh` | Linux script, run by Systems Manager every 2 hours, that reports what's using your servers | Coming soon |
| `templates/shutdown-runbook.yaml` | Shutdown tool that only you can run | Coming soon |

## The pre-check, line by line

[`templates/precheck.yaml`](templates/precheck.yaml) creates **one IAM role** and nothing else.

**What it can do:** `cloudwatch:ListMetrics`. That lists metric *names* only, so TinyDevOops can see whether the `AWS/Billing` `EstimatedCharges` metric exists. That metric exists only when *Receive CloudWatch billing alerts* is turned on, which TinyDevOops needs.

**What it can't do:** read metric values, read your bill, see your resources, or change anything.

**Who can use it:** only one role in TinyDevOops' AWS account (`arn:aws:iam::481652369848:role/tinydevoops-precheck-lambda`), and only with the one-time external ID shown to you on [tinydevoops.com/precheck](https://tinydevoops.com/precheck). The external ID stops anyone else from using a role ARN they found.

**How to remove it:** delete the `TinyDevOopsPrecheck` stack in CloudFormation.

## Check you're installing this exact file

AWS's one-click launch link needs the template in S3, so tinydevoops.com serves it from a public S3 bucket. That file is published from this repository. To confirm the two match:

```sh
curl -s https://tinydevoops-templates-481652369848.s3.us-east-1.amazonaws.com/precheck.yaml | sha256sum
curl -s https://raw.githubusercontent.com/tinydevoops/tinydevoops/main/templates/precheck.yaml | sha256sum
```

The two hashes should be identical.

## Feedback and security

Questions and ideas: open an issue. Found a way any template could do more than it says? Please report it privately; see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
