# Privacy Policy — Decision Records for Jira

**Last updated:** July 2026

---

## What this app does with your data

Decision Records for Jira is a Forge app that runs entirely on Atlassian's
infrastructure. It stores decision record content (titles, context, decisions,
consequences) and issue-link metadata inside Atlassian Forge storage — the
same infrastructure that hosts Jira itself.

---

## Data we store

| Data | Where | Why |
|---|---|---|
| Decision record fields (title, context, decision, consequences, alternatives) | Atlassian Forge storage | Core app function — persisting your decisions |
| Issue-to-decision links | Atlassian Forge storage | Showing linked decisions on issue panels |
| Confluence space key and promotion settings | Atlassian Forge storage | Remembering your Confluence configuration |
| Atlassian account ID (used as decider when accepting a decision) | Atlassian Forge storage | Audit trail for accepted decisions |

**No data is stored outside Atlassian's infrastructure.** There are no external
servers, databases, analytics services, or third-party recipients.

---

## Data we do NOT collect

- No personal information beyond what Jira already holds (account IDs)
- No usage analytics or telemetry
- No content of Jira issues beyond the issue key
- Nothing is sent to any server outside Atlassian

---

## Atlassian platform

All data stored by this app is subject to
[Atlassian's Privacy Policy](https://www.atlassian.com/legal/privacy-policy)
and governed by the same data residency rules as your Jira Cloud instance.

---

## Confluence

When you use the Confluence promotion feature, the app calls the Confluence
REST API on behalf of the logged-in user (using Atlassian Forge's `asUser`
pattern). The call creates or updates a Confluence page using content you
explicitly wrote in the decision record. No additional data is sent to
Confluence beyond what you choose to publish.

---

## Data deletion

Deleting the app from your Jira site removes all associated Forge storage
data within Atlassian's standard retention period.

---

## Contact

Questions or data requests: **baljit4495@gmail.com**

---

*This app runs on Atlassian infrastructure under the
[Runs on Atlassian](https://developer.atlassian.com/platform/forge/runs-on-atlassian-program/)
programme.*
