# Try ChangeProof

ChangeProof gives every production change a receipt in Jira: who asked for it, who wrote it, who independently approved it, and when it reached production. It is two Atlassian Forge apps, built for Codegeist 2026. A Marketplace listing is in review; until it is approved, these links install the same apps the judges use.

## 1. Install the Jira app

You need a Jira Cloud site where you are a site admin. An organization admin installs it, because ChangeProof reads Teamwork Graph. Rovo is needed only for the Rovo agent and the MCP tools; everything else works without it.

**[Install ChangeProof for Jira](<https://developer.atlassian.com/console/install/7e2b7ab8-6151-4992-90d3-05293da7fd90?signature=AYABePXpC%2Fkcor7dm0Py6ayBkVgAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBDr8sKSVzrpwHbAL3%2FQm8fwAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDDAlRcbBbN1olfvdWwIBEIA74ZvjRJHE7gc%2F1JO4LryGzv%2BoFSe58Jo4z7N%2Fm60g7sb5xf8gvx41GZEt%2BjwmkIk9njzxnmJOy25582IAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgFYWMTDRUtGubg9cMYEYjVFAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMSxSLSqBmWmmpYphgAgEQgDsssjhTB%2BzTW916UNzj61%2FwnIb4sD6P4DoNm3n0cti%2BFdzEbAJzD8Wf4ISAb5u1ssJAswJO21VbsPh4kgAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAXO%2BnKNK8unmWeP%2BXlTqm5gAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAwCWfzxASl3TZi4j1QCARCAO1F%2BumlzRVyD2pxRs0fKrCE7rcvuVpzEDyYUGmfHb5gzuvQr41tdyTu4yDcmJc%2Fa%2Fafnm%2BCy165SBnB3AgAAAAAMAAAQAAAAAAAAAAAAAAAAAOgUz3kzqdABx6Wjw32Saoz%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKPOxo5KnkIZAB2PA0J1AI5XQunqMs6YDfpCQXQ8%2BSRJWcxFrGk9n5E0gcfBvEZKTCzvI7KCJgZXXfpaE%2BctFfYyB8%3D&product=jira>)**

Then open **Apps > ChangeProof**. If the page says "ChangeProof is setting up", wait a few minutes: it sets up its storage after install and tries again by itself.

## 2. Load the demo data

On the empty change ledger, click **Load demo data**. It takes about 30 seconds. The ledger opens on a demo quarter of 41 changes for Northwind Payments, a fictional fintech with fictional people. Demo rows are labeled Demo; you can clear them in **Jira settings > Apps > ChangeProof settings**.

- Click any row to see its receipt, check by check, with the source and time of each fact.
- **Weekly review**: the week of Sep 28 has 3 reviews due.
- **Auditor packet**: generate a packet as HTML and the full population as CSV. With demo rows, every page says "DEMO DATA, NOT EVIDENCE".
- **How it works**, at the top right, explains it in 24 seconds.

## 3. Optional: connect your own Bitbucket workspace

For real pull requests and deployments, you need a Bitbucket Cloud workspace where you are an admin, a repository with Pipelines that deploys `main` to the Production environment, and a second account with write access, to approve.

**[Install the ChangeProof collector for Bitbucket](<https://developer.atlassian.com/console/install/b380d6b7-4552-400e-82b4-c9de286f1cb0?signature=AYABePUoZeA41NcyiMvJ957TxGAAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBUWcXefjmzgd4Q%2FO35EA7IQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDK9Y5wDiXVYiwjxBswIBEIA7qx98ayVBPTIjfUIKl1HwkAX9O0J8EwtUZai76Mx5dl36iaDkqdXDRRnA%2BUBD2TRpIGjHFtVkTJK4fZ4AB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgENeY1SBMsyzKvFE7KFUNWBAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMB%2BnUeUgcQWj3AZ%2FNAgEQgDvTIFBBQZS2VpeysE5IACKH%2FI60P%2BBgdY2Fv8W844pkOl5h8%2FppiCB9DX4lqCAR9AQgGVZ95FmQvDTzlwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASlQkCmsNlRDmFoXoHaUzfoAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxE1DWHouk79WMTnTsCARCAO0jKYBvzauFSWhw9r4loDe5C8XtiwTpuuQ0kUwn8SfC%2FfeHS%2F6AGwBe50iouU1%2FPxv2%2BwKVV5afY9dpNAgAAAAAMAAAQAAAAAAAAAAAAAAAAAKhxDDHAPJV%2BEQsupLmrb2b%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKaxc1JXAmG31eXKPxX74dwSmgh4HfCz5yT2P8QBhH37fx2Cz3%2FywOkBoUHR2Fw9%2B4scTCbem4jvpkHDpc6OKR9YpY%3D&product=bitbucket>)**

1. In Jira, open **Jira settings > Apps > ChangeProof settings > Connection > Collector relay**. Copy the web trigger URL, click **Generate secret** and copy the secret. Jira shows it once.
2. In Bitbucket, open the workspace settings, then **ChangeProof** under **Forge Apps**. Paste the URL and the secret, click **Save**, then **Send a test event**.
3. Push any commit to `main` once, so the pipeline deploys: ChangeProof needs an earlier deployment to tell which commits shipped. It lists that push as a Gap (a production deployment with no pull request), which is the rule working.
4. Open a pull request from a branch whose name includes a Jira work item key, approve it from the second account, and merge it. The work item's **Change evidence** panel shows what the change gets, before and after the merge. In the ledger, set **Period** to **This quarter** to see it; the ledger opens on the demo quarter while demo data is loaded.

More on reading the receipts, the weekly review, the auditor packet, Rovo and the settings: [the setup guide](docs/README.md).

Questions: prasad@prasadtilloo.com
