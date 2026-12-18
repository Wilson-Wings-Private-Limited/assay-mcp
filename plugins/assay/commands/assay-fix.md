---
description: Fix every open bug Assay found, on the staging branch, and tell Assay
---
Use the assay skill. Call list_open_findings, then work through each finding: verify it in the code, fix real bugs on the branch staging runs, deploy staging the way this team does, and reply_to_finding with "fixed" and the commit, or "not_a_bug" with the reason. Then call list_data_requests and answer each one with real test data or "cannot". Finish with a short summary of what you fixed, what you rejected and what is waiting on a person.
