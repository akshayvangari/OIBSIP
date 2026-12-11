# Test Results Summary

## Environment recorded in the conversation

- DVWA running locally at `127.0.0.1` inside Kali Linux.
- DVWA Security set to Low before testing.
- Module: Vulnerability: SQL Injection.
- Date shown in evidence: December 11, 2026.

## Results

| Test | Submitted User ID | Observed result | Evidence |
|---|---|---|---|
| Normal lookup | `1` | A user record was returned. The screenshot shows the normal input and the beginning of its output; browser autocomplete overlaps part of the result. | [01-normal-input.webp](evidence/01-normal-input.webp) |
| True condition | `1' AND '1'='1' #` | Output shows `First name: admin` and `Surname: admin`. | [02-true-condition.webp](evidence/02-true-condition.webp) |
| False condition | `1' AND '1'='2' #` | No user record fields are shown. | [03-false-condition.webp](evidence/03-false-condition.webp) |

## Interpretation

The true and false conditions produced different result behavior, consistent with the input changing the database query logic. The screenshots document a successful demonstration against DVWA. They do not include a fixed-build retest, source inspection, or production target assessment.

## Evidence integrity

The three files are the screenshot attachments from the referenced conversation, copied into this folder and renamed by test order. No additional tests were run for this report, and no result has been added beyond the conversation and visible screenshots.
