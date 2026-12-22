# Marshal for Jira and Confluence: Privacy Policy

Last updated: December 2026

Marshal is a Forge app for Atlassian Jira and Confluence, published by Narendra Sahu ("I", "me"). This policy explains what Marshal reads, what it stores, where, and for how long. Contact: narendrasahu1@gmail.com.

## In short

- Marshal runs entirely on Atlassian's Forge platform. It has no servers of its own and sends no data outside Atlassian.
- It reads your Jira and Confluence content only to check it for instructions aimed at AI agents, and stores only what it needs to show findings, keep an audit trail, and undo agent changes.
- I (the developer) cannot see the text of your work items, pages or comments, or Marshal's stored data, which lives in your site's Forge storage. I can see Forge's standard app logs (described below), which your admin can switch off.
- Marshal does not sell, share or use your data for advertising or to train AI models.

## What Marshal reads

When content is created or edited, when an admin runs *Scan my site*, or when an agent reads through Marshal's Safe read or Safe search actions, Marshal reads:

- Jira work items: summary, description, comments, labels, status, priority, assignee and change history.
- Confluence pages and their comments, labels, titles and restrictions.
- Text attachments on Jira work items and Confluence pages. Jira Service Management requests are checked as Jira work items.
- The display names and account IDs of the people who last changed that content, so findings can say who changed what.

## What Marshal stores

All of this is kept in Forge storage for your site:

| Data | Why | How long |
|---|---|---|
| Verdict for each checked item: grade, short reasons, a short quote of the flagged text, who last changed it and when | Labels, the work item panel and page byline, the dashboard | Until the item is checked again, or the app is uninstalled |
| A cache of AI check results, keyed by a hash of the text (no copy of the text itself) | So unchanged text is never checked twice | Until the app is uninstalled |
| Read log: when an agent read through Marshal, the account it ran as, its search text (shortened), the titles and grades of what it read | Shows what agents read before they acted | 30 days |
| Releases: who released which part, the reason, and a hash of the released text | Release bound to exact content; audit trail | Latest 100 entries in the log; the release itself until the content changes or is revoked |
| Undo log and archive: who ran an undo, what was put back, and the text of any comment Undo removed | Audit trail, and so a removed comment can be recovered | Latest 100 undo runs; archived comment text until the app is uninstalled |
| Label-removal log and hold log: who removed a Marshal label, which pages were held or released | Audit trail | Latest 200 and 100 entries |
| Settings and monthly AI spend counters | Configuration and the spend cap | Until the app is uninstalled |
| Demo records (only if an admin clicks *Create demo*, later *Re-create demo*) | Recreate and reset the demo | Until the app is uninstalled |

## App logs

Like every Forge app, Marshal writes short technical logs so problems can be found and fixed. They hold item keys and page IDs, the grade Marshal gave, error codes and, for a bulk-change alert, the display name of the account involved. Page and attachment names can appear in error lines. Marshal never writes the text of your work items, pages or comments to its logs.

Atlassian keeps these logs and, by default, lets me, the developer, view them in Atlassian's developer console. They do not leave Atlassian. Your site admin can turn off log sharing for Marshal at any time in Atlassian Administration, and can download the logs to see exactly what is shared.

## AI processing

Text that needs a closer look is checked by an Atlassian-hosted model through Forge LLMs. The text goes to Atlassian's model hosting, not to the developer or any other third party, and is processed under Atlassian's terms for Forge LLMs. Marshal stores only the result.

## Changes Marshal makes to your content

Marshal adds and removes its own labels (`marshal-quarantined`, `marshal-review`, `marshal-checked`). If an admin turns on *Hold for review*, it adds and removes read restrictions on quarantined Confluence pages. *Undo* changes only what an admin selects and confirms. *Create demo* (later *Re-create demo*) adds synthetic demo work items to a project the admin names, and a demo space with pages if Confluence is installed.

## Who can see Marshal's data

Only Jira administrators of your site can open the Marshal dashboard, export the CSV evidence file, release, revoke or undo. People who can see a work item or page can see its Marshal panel for that item.

## Deleting data

Uninstalling Marshal removes your site's access to its stored data, and Atlassian deletes Forge app storage under its own data retention process. To ask about your data, write to narendrasahu1@gmail.com.

## Changes to this policy

If this policy changes, the new version will be posted at the same address with a new date.
