# OIBSIP Task 3 — SQL Injection Demonstration

This folder documents a controlled SQL injection demonstration against the user's local DVWA instance. The report distinguishes observed results from interpretation; no results were inferred beyond the available conversation and screenshots.

## Contents

- [Vulnerability report](vulnerability_report.md) — scope, evidence, impact, limitations, and finding.
- [Remediation guidance](remediation.md) — PHP and Python parameterized query examples and secure handling notes.
- [Test results](test_results.md) — recorded inputs, visible results, and evidence caveats.
- [Evidence](evidence/) — the three screenshots attached to the referenced conversation.

## Observed summary

DVWA's SQL Injection module was accessed at `http://127.0.0.1/DVWA/` in a Kali Linux virtual machine. In the conversation, DVWA Security was set to **Low** before the test. The normal `1` input returned a user record; the true condition returned the `admin` record; and the false condition returned no user record. This demonstrates that the tested input influenced SQL query behavior in this local training application.

## Evidence files

1. `evidence/01-normal-input.webp` — normal User ID `1` submission.
2. `evidence/02-true-condition.webp` — true-condition submission; `admin` / `admin` record shown.
3. `evidence/03-false-condition.webp` — false-condition submission; no result record shown.

The first screenshot has browser autocomplete suggestions open over part of the returned output. The conversation attachment labels and timestamps identify the screenshots; the images are included here as received. No additional screenshots or test runs were fabricated.

## Scope and safety

The recorded activity was against the local DVWA lab at loopback, not a third-party target. The payloads are included only to document this controlled demonstration. Do not run them against systems without explicit authorization.
