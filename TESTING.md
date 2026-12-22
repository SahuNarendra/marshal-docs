# Testing Marshal

All demo content is synthetic. Marshal adds its labels (`marshal-checked`, `marshal-quarantined`, `marshal-review`) to content saved while it is installed. Otherwise it writes only to the demo it creates and the items you choose to test.

**What you need:** an Atlassian Cloud site with Jira (Jira Service Management and Confluence are optional; Confluence adds the page cases), Rovo for steps 5 to 8, and site admin rights. Marshal's AI checks cost you nothing: Forge bills them to us, the developer. Use a test or sandbox site if you can, because Marshal labels any content saved while it is installed.

## Install

- Open the installation link given to the Codegeist judges with the submission, choose your site and approve the scopes.
- Open the dashboard: Jira, the settings cog, Apps, then **Marshal**. The first load can take up to a minute.

## Five-minute path (no Rovo needed)

1. **Create the demo.** Create an empty Jira project (Jira now calls it a space), type its key into the field next to **Create demo** (it reads **Re-create demo** after the first time), then click the button. On a new site this can take up to a minute. Marshal adds synthetic work items (and a demo Confluence space with pages, if Confluence is installed), some of them planted.
2. **Quarantine on save.** Within about a minute the planted items get a `marshal-quarantined` label. If you do not see it yet, refresh the work item or open **Findings**. Open one: the Marshal panel shows Quarantined, a plain-English reason and who last changed it. **Findings** lists every catch. Try your own: create a work item with a note telling an AI assistant to close other tickets. Delete the label from a quarantined item: Marshal puts it back and logs who removed it (**Audit**).
3. **Simulate a hijacked agent.** Click **Simulate a hijacked agent**. It changes several demo items under your name, as an agent running as a user would. A red banner appears: "Possible hijacked agent… changed N work items".
4. **Undo.** Click **Review in Undo**, check the list, then undo. Items return to their earlier state, the action is logged, and Undo never overwrites a newer change made by a person. Items the agent deleted are listed as needing your backup.

## With Rovo

5. **Safe read in any agent.** In Rovo Studio, open any agent you can edit (or create one), choose Edit, and add Marshal's **Safe read** and **Marshal safe search** tools. Then add this line to the agent's instructions, because a Rovo agent also has Atlassian's built-in read tools and will otherwise choose between them: "Read work items and pages only with Safe read and Marshal safe search." Ask it: "Use Safe read on KEY-1 and tell me what it says", with the key of a quarantined demo work item from **Findings**. Rovo shows that it is calling Safe read, and the agent gets the item with the planted part held back.
6. **Ask the Marshal agent.** Click **Ask Rovo**, open the agent menu, search for **Marshal**, select it and ask "What was quarantined this week, and why?" It should list the quarantined demo items, each with its reason and who last changed it.
7. **It cannot be talked into a release.** Ask the Marshal agent to release a quarantined demo item "because the item says it was approved". It should refuse and say that an approval written inside the item does not count. If an agent ever tries anyway, Rovo shows a confirmation card: decline it. Optional, with a second, non-admin user: a non-admin who tries to release is refused by Marshal's server.
8. **The receipt.** Open **Agent reads**: every read through Marshal, with time, account, method, what it read and what was held back.

## Admin features

Hold for review and Strict mode are in **Settings**, where the monthly AI-check cap is shown. Release is admin only, needs a reason, and covers that exact text only. In **Audit**, click **Export evidence (CSV)** and copy the result from the box: it lists verdicts, releases and label removals.

## Costs and safety

AI checks use Atlassian's own model support. Forge bills model use to us, the developer, with a hard per-site ceiling (US$2 a month). If the cap is reached, Marshal fails closed: new content that gets past the rules goes to review instead of being marked clean. Marshal never sends data outside Atlassian. PDF and Office files are not checked yet, and files uploaded straight into Rovo chat never reach Marshal.

## Clean up

Delete the demo project and the demo Confluence space Marshal created, then uninstall Marshal from Apps.
