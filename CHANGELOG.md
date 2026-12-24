# Changelog

## Release snapshot, Dec 6, 2026

This repository begins here. Its first commit is a release snapshot: the project as it stood on
Dec 6, 2026, with everything the entries below describe. The work was done between Nov 10, 2026 and
Dec 6, 2026 in a development repository, which is kept separately with every commit, branch, tag
and date. The dates in each file's header are from that history. A commit that an entry below
names belongs to that history and is not in this repository.

## Unreleased

- **The tests' resource lookup is typed.** `_resource` in `tests/test_infra.py` returned an item
  of blocks typed `Any`. mypy 2.4.1 let that pass; mypy 2.5.0 reports it as `Any` returned from a
  function declared to return `dict[str, Any]`, so the update to 2.5.0 failed the checks. The
  lookup now reads the resources as what they are, each a type, then a name, then its arguments,
  as all 12 resources of the root are, so what it returns is typed. No test here calls the
  lookup; called for each of the 12, it returns that resource. The 8 tests pass, and the types
  pass on mypy 2.4.1 and on 2.5.0.
- **The release repositories of the two apps.** `deployers` names ai-operations (1486330636)
  and eeoc-charge-intake (1486329994) by the ids of their release repositories, which began
  with a release snapshot on Dec 6, 2026. Applying this version moves the trust to them.
- **A way to write from here.** Under the link to the case study, the README gives the email address,
  with a subject that says the email came from this repository, so a reader who found the project on
  GitHub can write without going to the site first.
- **SECURITY.md** says to delete Terraform's user and key if the platform is torn down, where it
  said when the trial ends: the account is paid, and `infra/README.md` gives the teardown.
- **The toolkit, v0.7.1 to v0.8.5.** Every `kds-*` package moves to utils v0.8.5, and the three
  checks the workflows take from it (hours, licences, sign-offs) move with them, so the project
  pins one commit of the toolkit. Nothing in this project's code changes for it, and no other
  locked package moves.
- **Permitted hours.** Every workflow job starts with the toolkit's hours check (utils v0.8.3) and
  has a timeout, so nothing starts when it could still be running on a weekday between 7:00 AM and
  5:00 PM in Chicago. Dependabot's weekly updates open on Saturday at 6:00 AM, Chicago time.
  CodeQL's scan and the sign-off check are left out, as a security control and a check that builds
  nothing.
- **Dependency licences.** A new CI job, `licences`, installs every dependency group and lists the
  licence each dependency declares, direct and transitive, failing on one outside the allowed list
  that no person has reviewed. `config/licences.toml` records what was reviewed and what waits, when
  anything is. Nothing here needed a review.
- **Sign-offs.** A pull request from another person needs each commit signed off under the Developer
  Certificate of Origin, version 1.1, now in `DCO`. The `dco` workflow checks it, and the README
  says what a sign-off is and what it is not.
- **filelock, 4.2.10 to 4.3.2,** past 17 advisories published against it since the last run of the
  audit, all mended by 4.3.0. Nothing else in the lockfile moves, and the audit passes again.
- **The account is paid.** It began as the 30-day trial and was upgraded before the trial ended,
  so nothing here calls it a trial or plans a teardown at the trial's end any more. The README's
  status says so, and its pairings table gives the cost in dollars, about $13.50 a month for both
  projects' daily runs, under the 7-credit quota. The setup notes say how to upgrade, and list
  what the first runs settled where they listed what was not yet known.
- **The monthly quota is 7 credits, where it was 20.** At $3.00 a credit that is a ceiling of about
  $21 a month on warehouse time, in place of $60; the daily runs use about 5 credits of it and bill
  about $13.50. It takes effect at the next `bash infra/snowflake.sh`. The README's Costs gives the
  figures in dollars.
- **First applied, Nov 10:** 65 resources, on an Enterprise trial. eeoc-charge-intake and
  ai-operations then loaded and built here, each job signed in as its own service user with its
  workflow's OIDC token: the EEOC's 127 seeds, models and tests in 30 s, the charging party's name
  masked by a masking policy, and AI operations' 128 in 32 s. The README's pairings table now holds
  both projects' measured times beside Databricks', from the same runs, and the credits used.
- **Each project's credits,** from the scheduled runs of Nov 11, in the pairings table and under
  Costs: 0.082 for the EEOC's daily run and 0.079 for AI operations', warehouse time and cloud
  services together, as Snowflake's metering reports them by the hour. They replace Nov 10's 0.19,
  which was read before all of that day's cloud services had been metered: the complete figure for
  its three loads and three builds is 0.23.
- **A link to the case study** on kevindstreet.com, under the README's first paragraph.
- **Where the first SQL runs,** in the README, the setup notes and the script's own words: a SQL
  file in Snowsight's Workspaces, which have replaced its worksheets.

## v0.1.0, Nov 10, 2026

- **The snowflake root,** for a Snowflake account on AWS: the `KDS` database with a schema per
  layer and one for each load's staging, every schema with managed access; an X-Small warehouse for
  each job (`LOAD_WH`, `BUILD_WH`, `READ_WH`) that suspends after a minute idle, under a monthly
  credit quota (20 by default) that suspends them all; a role for each job, `LOADER`, `BUILDER` and
  `READER`, with what each may do; and `PERSONAL_DATA_READER`, granted to no one, for the projects'
  masking policies.
- **Secretless service users:** one per deploying repository and job, signed in with the
  workflow's GitHub OIDC token through Snowflake's workload identity federation. Each trusts one
  subject, the repository by name and id and the job's GitHub environment, `snowflake-load` or
  `snowflake-build`, with an audience scoped to the account. No password or key exists for them.
- **`infra/snowflake.sh` applies it** from AWS CloudShell, its state in the account's Terraform
  state bucket under `aws-snowflake/`. Terraform signs in as `KDS_TERRAFORM`, with a key pair made
  in CloudShell's home that never leaves it; the script prints the SQL that makes the user, to run
  once in a Snowsight worksheet. `-destroy` tears everything down when the trial ends.
- 8 tests: the Terraform parsed and its rules checked without an account.
