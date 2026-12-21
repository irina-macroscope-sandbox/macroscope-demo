---
title: Customer Data in Logs
input: full_diff
conclusion: failure
maxBudgetPerRun: 2
---

Check whether code changed in this PR writes customer data to logs,
console output, or error messages.

Customer data means names, email addresses, phone numbers, street
addresses, payment details, passwords, or access tokens.

Only review code. Ignore documentation and Markdown files.

Fail if you find a case. Give the file and line, say in one plain
sentence why it is a risk, and suggest a safer version.

Pass if you find none. Internal IDs, such as a user ID, are fine.
