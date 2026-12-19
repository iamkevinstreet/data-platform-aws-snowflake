# Data platform: AWS with Snowflake

[![ci](https://github.com/iamkevinstreet/data-platform-aws-snowflake/actions/workflows/ci.yml/badge.svg)](https://github.com/iamkevinstreet/data-platform-aws-snowflake/actions/workflows/ci.yml)
[![codeql](https://github.com/iamkevinstreet/data-platform-aws-snowflake/actions/workflows/codeql.yml/badge.svg)](https://github.com/iamkevinstreet/data-platform-aws-snowflake/actions/workflows/codeql.yml)

Where projects run on Snowflake, in a Snowflake account on AWS. Every project follows the same
blueprint, and this is its bottom layer: the place its data lands and its warehouse runs. This
repository provisions it, in Terraform: a database with a schema per layer, a small warehouse for
each job under a monthly credit quota, a role for each job, and a service user for each project's
jobs that signs in with its GitHub workflow's token, so no password or key exists for any job. It
is the second of six platform repositories, one for each pairing of AWS, Azure or Google Cloud with
Databricks or Snowflake.

Case study: <https://kevindstreet.com/projects/data-platforms-databricks-snowflake/>

Interested in how this was developed or tested? Or just interested in talking? Email [info@kevindstreet.com](mailto:info@kevindstreet.com?subject=From%20GitHub%3A%20data-platform-aws-snowflake). One or two sentences is enough to start.

This repository begins with a release snapshot of the project, made on Dec 6, 2026. The work
behind it is older, and [CHANGELOG.md](CHANGELOG.md) says where its history is kept.

## Status

| Part | State |
| --- | --- |
| The snowflake root | Applied on Nov 10, 2026, from CloudShell: the `KDS` database and its 12 schemas, three X-Small warehouses under the monthly quota, four roles and their grants, and a service user for each deploying repository's two jobs, 65 resources in all |
| Deploying here | [eeoc-charge-intake](https://github.com/iamkevinstreet/eeoc-charge-intake) and [ai-operations](https://github.com/iamkevinstreet/ai-operations): every day each loads and then builds here, each job signed in as its own service user, beside DuckDB and Databricks. The EEOC's load masks the charging party's name with a masking policy, and its build checks that it read every name masked |

The account began as Snowflake's 30-day trial, chosen at sign-up: Enterprise edition, which masking
policies need, on AWS. It was upgraded before the trial ended and is a paid account now, billed on
demand by the credit, with the monthly quota as its ceiling (see Costs).

## What it provides

| Piece | What it is | Where |
| --- | --- | --- |
| Database `KDS` | A schema per layer (raw, staging, intermediate, reference, the marts) and one for each load's staging, each with managed access | [infra/snowflake/main.tf](infra/snowflake/main.tf) |
| Warehouses | `LOAD_WH`, `BUILD_WH` and `READ_WH`, X-Small, suspended after a minute idle, so each job's credits show on their own | [infra/snowflake/main.tf](infra/snowflake/main.tf) |
| Credit quota | `KDS_MONTHLY`: a notice at half and four fifths, every warehouse suspended at the quota (7 credits a month by default, about $21 at $3.00 a credit) | [infra/snowflake/main.tf](infra/snowflake/main.tf) |
| Roles | `LOADER` writes raw, `BUILDER` reads raw and writes the models, `READER` reads the marts; `PERSONAL_DATA_READER`, granted to no one, is the one role a project's masking policy shows a personal field to | [infra/snowflake/main.tf](infra/snowflake/main.tf) |
| Service users | One per deploying repository and job, such as `EEOC_CHARGE_INTAKE_LOAD`, signed in by GitHub's OIDC token: the subject names the repository by name and id and the job's GitHub environment | [infra/snowflake/main.tf](infra/snowflake/main.tf) |
| Deployers | The repositories with service users, each by owner/name and numeric id | [infra/snowflake/variables.tf](infra/snowflake/variables.tf) |
| Apply script | Applies the root from AWS CloudShell, signing Terraform in with a key that never leaves CloudShell | [infra/snowflake.sh](infra/snowflake.sh) |

## How a project deploys here

1. Add its repository to `deployers` in [infra/snowflake/variables.tf](infra/snowflake/variables.tf),
   by owner/name and numeric id (`gh api repos/OWNER/NAME --jq .id`), and apply again.
2. In that repository's settings, set the secret `SNOWFLAKE_ACCOUNT` (ORGNAME-ACCOUNTNAME) and the
   variable `SNOWFLAKE_DATABASE` (`KDS`), and make two environments, `snowflake-load` and
   `snowflake-build`, each limited to the main branch.
3. Run the load in a job with `environment: snowflake-load` and the build in one with
   `environment: snowflake-build`, each with `id-token: write`. Each asks GitHub for a token whose
   audience is the account's address, `https://orgname-accountname.snowflakecomputing.com`, and
   signs in with it (`authenticator: workload_identity`, provider `OIDC`), as its own service user
   with its own role. No other credential is needed.

Anything that names the account is a secret, not a variable, because a public repository's logs
are public.

## Set up or change it

From AWS CloudShell, as [infra/README.md](infra/README.md) describes: clone this repository and run
`bash infra/snowflake.sh`. The first time, it prints the SQL that makes Terraform's own service user,
to run once in Snowsight, in a SQL file under Workspaces. Terraform shows its plan and waits for a
yes; read the plan before answering, as it should change only what was edited.

## The pairings

The same projects, deployed on each pairing and measured the same way. This repository's row is
in bold.

| Pairing | Setup | The EEOC's daily run | AI operations' daily run | Cost | Who the jobs run as |
| --- | --- | --- | --- | --- | --- |
| [AWS with Databricks](https://github.com/iamkevinstreet/data-platform-aws-databricks) (Free Edition) | Terraform from CloudShell with a workspace token; account groups made by hand | Loads in 55 s and 17 s, then all 127 seeds, models and tests in 70 s | Load in 58 s, then all 128 in 68 s | Nothing | One person's token, the owner of what it makes; a column mask hides names from everyone |
| **AWS with Snowflake (Enterprise, on demand)** | **Terraform from CloudShell with a key that never leaves it** | **Loads in 32 s and 22 s, then all 127 seeds, models and tests in 30 s** | **Load in 34 s, then all 128 in 32 s** | **About $13.50 a month for both: 0.082 credits for the EEOC's daily run and 0.079 for AI operations' on Nov 11, at $3.00 a credit, under a 7-credit monthly quota** | **A service user per job, by GitHub's OIDC token; a masking policy hides names from every role** |

Measured in the same daily runs on Nov 10, on the same commits: eeoc-charge-intake's
[42887179186](https://github.com/iamkevinstreet/eeoc-charge-intake/actions/runs/42887179186) and
ai-operations' [42887184672](https://github.com/iamkevinstreet/ai-operations/actions/runs/42887184672).
A load runs from its command's start to dlt's report that it finished, the EEOC's review exports
first, then the EEOC's national table; a build is dbt's own clock. The credits are from the
scheduled runs of Nov 11, which fell in different hours, so each project's show on their own (see
Costs).

## Costs

An X-Small warehouse is billed by the second while it runs, a minute at least each time it starts,
and suspends after a minute idle. The scheduled runs of Nov 11 fell in different hours, so
Snowflake's own metering, which reports each warehouse by the hour, shows what each project uses
in a day:

| Daily run, Nov 11, in credits | `LOAD_WH` | `BUILD_WH` | Cloud services | Credits used |
| --- | --- | --- | --- | --- |
| [eeoc-charge-intake](https://github.com/iamkevinstreet/eeoc-charge-intake/actions/runs/42967708733) | 0.0352 | 0.0322 | 0.0144 | 0.0818 |
| [ai-operations](https://github.com/iamkevinstreet/ai-operations/actions/runs/42973251542) | 0.0319 | 0.0311 | 0.0161 | 0.0791 |

Credits used are what the metering and the monthly quota count: the two warehouses' time, plus
cloud services, the work Snowflake does outside a warehouse. Both projects together use 0.16 a day.
The bill is a little less, since Snowflake charges for a day's cloud services only above a tenth of
that day's warehouse credits: a day of these two runs alone bills about 0.15. Storage for a few
megabytes is negligible.

In dollars, at Snowflake's list price of $3.00 a credit for this edition and region, the daily runs
bill about $13.50 a month. The monthly quota is the ceiling, whatever goes wrong: at 7 credits,
about $21, every warehouse is suspended once its running queries end, and at once a tenth over,
about $23. The quota counts a little more than the bill does, about 5 credits in a month of these
runs, so it leaves room for a dozen reruns and no more.

## Layout

```text
infra/snowflake/    the database, warehouses, quota, roles, grants and service users
infra/snowflake.sh  every apply, and the teardown, from AWS CloudShell
infra/terraform.sh  what the script sources: Terraform's install and the state bucket
tests/              the Terraform read without a Snowflake account
```

## Permitted hours

Development, builds, tests, licence scans, deployments and data refreshes run only outside weekdays
7:00 AM to 5:00 PM in Chicago (America/Chicago, daylight saving included). Every job in this
repository's workflows starts with the permitted-hours check from
[utils](https://github.com/iamkevinstreet/utils#permitted-hours), which refuses a job that could
still be running when those hours begin, with 15 minutes kept in reserve. Dependabot opens its
weekly updates on Saturday at 6:00 AM, and the workflow that lands them runs at 09:17 UTC on
weekdays, 3:17 or 4:17 AM in Chicago.

What this does not control: GitHub may start a scheduled workflow late, which the check allows for;
Dependabot opens a security update when an advisory appears, at any hour; CodeQL's scan is a
security control and is left out; and nothing on GitHub stops a push.

## Testing

```bash
make install   # the checks' environment, from uv.lock
make check     # lint, format, strict types and the code standard
make test      # 8 tests: the Terraform parsed and its rules checked
```

CI also runs `terraform fmt` and `terraform validate` on the root.

## Dependency licences

The `licences` job in CI installs every dependency group and lists the licence each dependency
declares, direct and transitive, from the installed packages. It fails on a licence outside the
allowed list that no person has reviewed. A package off the list would be recorded in
`config/licences.toml`, as kept by a person's decision or as waiting for one; nothing here is, so
there is no such file yet.

On Dec 6, 2026 it listed 61 Python packages, and none needed a review.

It reads what packages declare, not licence texts; it does not list system libraries, GitHub Actions
or what a hosted runner brings; and a pass means nothing new needs a look, not that anything is
owned or cleared.

## Contributing

Changes come in as pull requests. Every commit in one must be signed off under the [Developer
Certificate of Origin](DCO), version 1.1: its message ends with a line `Signed-off-by: Your Name
<you@example.com>` that names the commit's author, which `git commit --signoff` adds. The `dco`
workflow checks each pull request from another person.

A sign-off is your own statement that you wrote the contribution, or otherwise have the right to
submit it, under this repository's licence, Apache-2.0. It does not transfer ownership: you keep the
copyright in what you wrote. Neither the line nor the check proves the statement true or the title
to the work clean. Commits made before this policy carry no sign-off, and none is added after the
fact.

A pull request's checks do not start on a weekday between 7:00 AM and 5:00 PM in Chicago; they run
when it is pushed to, or run again, outside those hours.

## Changelog and license

[CHANGELOG.md](CHANGELOG.md) lists every change, and [SECURITY.md](SECURITY.md) how to report a
vulnerability. Apache 2.0: see [LICENSE](LICENSE) and [NOTICE](NOTICE).
