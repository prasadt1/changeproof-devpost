# ChangeProof

ChangeProof gives every production change a receipt: who asked for it in Jira, who wrote it (a person or a coding agent), who approved it independently, and when it reached production. Fixed rules decide every result; no AI model does.

Questions: support@prasadtilloo.com. Privacy policy: https://gist.github.com/prasadt1/dff066e816df39aad480988957744ba9

## What it needs

- Jira Cloud. An organization admin installs ChangeProof, because it reads Teamwork Graph.
- Rovo on the site, for the ChangeProof agent and its MCP tools. Everything else works without Rovo.
- Bitbucket Cloud, for live events from your own repositories. Demo data needs none.

## 1. Install and try it on demo data

1. Install ChangeProof from the Atlassian Marketplace or from the links in [TRY.md](../TRY.md), then open **Apps > ChangeProof**. If the page says "ChangeProof is setting up", wait a few minutes; it sets up its storage after install and tries again by itself.
2. Click **How it works** at the top right for a short explanation.
3. On the empty change ledger, click **Load demo data**. In about 30 seconds the ledger shows a finished quarter, Jul 1 to Sep 30, 2026, for Northwind Payments, a fictional fintech: 41 changes, 13 of them written by coding agents. Demo rows are labeled Demo everywhere, and the same rules that judge live events judge them.
4. Click any row. The change detail shows the receipt, each check with its reason, and the source and time of every fact.
5. To remove demo data later: **Jira settings > Apps > ChangeProof settings > Demo data > Clear demo data**.

## 2. Connect Bitbucket

Bitbucket events reach ChangeProof through the ChangeProof Collector, a free companion app for Bitbucket Cloud. It signs each batch of events and sends it to the web trigger of your ChangeProof installation, and nowhere else.

1. As a workspace admin, [install the ChangeProof Collector](https://developer.atlassian.com/console/install/b380d6b7-4552-400e-82b4-c9de286f1cb0?signature=AYABePUoZeA41NcyiMvJ957TxGAAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBUWcXefjmzgd4Q%2FO35EA7IQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDK9Y5wDiXVYiwjxBswIBEIA7qx98ayVBPTIjfUIKl1HwkAX9O0J8EwtUZai76Mx5dl36iaDkqdXDRRnA%2BUBD2TRpIGjHFtVkTJK4fZ4AB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgENeY1SBMsyzKvFE7KFUNWBAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMB%2BnUeUgcQWj3AZ%2FNAgEQgDvTIFBBQZS2VpeysE5IACKH%2FI60P%2BBgdY2Fv8W844pkOl5h8%2FppiCB9DX4lqCAR9AQgGVZ95FmQvDTzlwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASlQkCmsNlRDmFoXoHaUzfoAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxE1DWHouk79WMTnTsCARCAO0jKYBvzauFSWhw9r4loDe5C8XtiwTpuuQ0kUwn8SfC%2FfeHS%2F6AGwBe50iouU1%2FPxv2%2BwKVV5afY9dpNAgAAAAAMAAAQAAAAAAAAAAAAAAAAAKhxDDHAPJV%2BEQsupLmrb2b%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKaxc1JXAmG31eXKPxX74dwSmgh4HfCz5yT2P8QBhH37fx2Cz3%2FywOkBoUHR2Fw9%2B4scTCbem4jvpkHDpc6OKR9YpY%3D&product=bitbucket) in your Bitbucket Cloud workspace.
2. In Jira, open **Jira settings > Apps > ChangeProof settings > Connection**. Under Collector relay, copy the web trigger URL, click **Generate secret**, and copy the secret. Jira shows it once.
3. In Bitbucket, open the workspace settings, then **ChangeProof** under Forge apps. Paste the URL and the secret, click **Save**, then **Send a test event**. The Collector relay box in Jira now shows when it last heard from your workspace.
4. Name a Jira work item key in the branch name or title of a pull request. The work item's **Change evidence** panel (under the Apps button) shows what the change would get if merged now.
5. Deploy with a Bitbucket Pipelines step that has `deployment: production`. ChangeProof compares each deployment with the one before it to tell which commits shipped, so the first deployment it sees in an environment reads Incomplete.

Pull requests and deployments that Teamwork Graph already links to your Jira work items are read without the collector, and graded B.

## 3. Read the results

Each change gets one result:

| Result | Meaning |
|---|---|
| Complete | Every check passed. |
| Controlled | Approved by an AI reviewer, low risk, and covered by the weekly review. |
| Exception | An emergency change, approved by an independent person in time. |
| Gap | A check failed. The change detail says which and what fixes it. |
| Incomplete | Evidence is missing. Never a failure. |

And one evidence grade, for how ChangeProof knows: **A** from Bitbucket events, **B** from Teamwork Graph, **C** inferred or missing.

An approval counts as independent only if the approver did not author the change, did not push a commit to it, and did not prompt the coding agent that wrote it. Settings can add the requester of the work item to that list.

On a gap, **Create remediation work item** opens a Jira work item with the fix in its description. The gap stays a gap; the ledger shows the work item's status next to it.

## 4. The weekly review

Low-risk changes that an AI approved or an agent wrote are allowed when a named person checks a sample of them every week. Open **Weekly review**, pick the week, and record each sampled change as reviewed or as an issue. An issue can create a follow-up work item in a project you name. The sample is drawn with a recorded seed, so anyone can reproduce it.

## 5. The auditor packet

Open **Auditor packet**, pick the period, enter your organization's name, and choose a random sample or paste the auditor's own list of changes. **Generate packet** gives the sampled receipts as one HTML file to print to PDF, and the full population as CSV. Under **Map the evidence to**, tick the frameworks your auditor tests (DORA, SOC 2, ISO/IEC 27001, PCI DSS, NIST SP 800-53, MAS TRM, the EU AI Act): the packet gains a page naming the controls each rule gives evidence for, direct or supporting, and what it leaves out. The receipts are supporting evidence, not certification.

## 6. Ask the ledger (Rovo)

Open Rovo chat, choose **View all agents**, then **ChangeProof**, and ask, for example, "Which changes have gaps, and why?" It answers from the ledger through five read-only actions.

The same five tools are available to MCP clients once a site admin switches them on. In Atlassian Administration, open the organization's apps page, follow "Looking for your Marketplace and third-party apps?" to the site's Connected apps, choose **View app details** on ChangeProof, and click **Enable tools** under "Expose tools to MCP-compatible apps". Atlassian warns that this lets the app act on behalf of users; ChangeProof's tools only read.

Server, if you installed from the links in [TRY.md](../TRY.md): `https://mcp.atlassian.com/forge/7e2b7ab8-6151-4992-90d3-05293da7fd90`

Server, if you installed from the Atlassian Marketplace: `https://mcp.atlassian.com/forge/c23989ea-5b10-48ff-adc9-8bbb0697cf52`

## 7. Settings

Jira admins change settings under **Jira settings > Apps > ChangeProof settings**: the rules in force, risk tiers, independent review, the accounts that are coding agents, the emergency path, the weekly review sample, who can open ChangeProof, and demo data. Each saved change becomes a new policy version, and the packet names the version in force.

## 8. Data and privacy

ChangeProof keeps its data in Forge storage on Atlassian's platform, one store per installation. The Jira app makes no outbound calls. It stores Atlassian account IDs, not email addresses. Details: the privacy policy linked above.
