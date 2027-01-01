# Abingdon Rides: an example AI TrustBOM record

**Abingdon Taxi Solutions is a fictional company, for demonstration only.**
Every declaration, provider name and answer in this repository is synthetic.

This repository shows what a repository looks like once
[AI TrustBOM](https://aitrustbom.com) is in use: the scan's record, the
team's declarations, and a sign-off made by a second person in a pull
request. The example report on
[aitrustbom.com/example](https://aitrustbom.com/example/) is exported from
this repository's `main` branch.

## What is here

| Path | What it is |
| --- | --- |
| `requirements.txt`, `config/models.yaml` | The product's "code": the files the scan reads. Not a runnable application. |
| `trust/card.json` | The record the scan wrote. |
| `trust/declarations.yml` | What the team declared because code cannot show it. |
| `trust/approvals.yml` | The approval: the fingerprint of the record that was signed off. |
| `trust/providers/` | The documents the declarations point to. |
| `.github/` | The pull-request check, the reviewer rule (`CODEOWNERS`) and the GitHub ruleset. |
| `workshop/`, `service/` | Files from the tutorial starter this example began as. |

## How it was made

It follows the
[AI TrustBOM tutorial](https://github.com/resolveinterim/aitrustbom-releases/blob/main/docs/tutorial/README.md),
starting from the
[starter repository](https://github.com/resolveinterim/abingdon-taxi-solutions).
One account made the changes and proposed the record; a different account,
the code owner of `trust/approvals.yml`, reviewed and merged the pull
request. That merge is the sign-off. The merged pull requests of this
repository are the approval history.

## Check the example report against this repository

Download the example pack from
[aitrustbom.com/example](https://aitrustbom.com/example/), clone this
repository, then:

```sh
npx trustbom verify <pack folder> --repo <path to this clone>
```

The first part checks that the pack's files are unchanged. The second checks
that the fingerprint, commit and approval the pack names are the ones on this
repository's `main`. Neither shows who produced the files or whether a
declaration is true.

## Terms

License terms: <https://aitrustbom.com/legal/terms/>. Privacy policy:
<https://aitrustbom.com/legal/privacy/>.

AI TrustBOM is a product of [Resolve Interim Ltd](https://resolveinterim.com).
