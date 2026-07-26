# Privacy Policy — Deep Cascade

_Last updated: 26 July 2026_

Deep Cascade is a Jira Cloud app built on Atlassian Forge. This policy explains what the app
stores, where it stores it, and who can reach it.

**Not legal advice.** Have a lawyer review this before you rely on it commercially, especially
if you sell into the EU or UK.

## What the app stores

**Option hierarchies.** The level names and option labels a Jira administrator imports, plus
the parent/child relationships between them. This is whatever your CSV contained.

**Selected values.** The path chosen on each Jira issue, stored as text (for example
`Asia > India > Bengaluru`). This is held by Jira as a normal custom field value, exactly like
any other Jira field.

The app does **not** collect names, email addresses, IP addresses, usage analytics, or any
personal information about the people using it.

Option labels are supplied entirely by your administrators. If you choose to put personal data
into an option label, that data is stored with the hierarchy — but the app neither inspects
nor transmits it.

## Where it is stored

All data is held in **Atlassian Forge storage**, inside your own Atlassian Cloud instance, in
the region Atlassian assigns to your site.

**No data leaves Atlassian's infrastructure.** The app makes no outbound network calls to any
third party. It has no servers of its own, no analytics provider, and no external dependencies
at runtime. This is what qualifies it for Atlassian's **Runs on Atlassian** programme.

## Who can access it

- **Your Jira users**, subject to your existing Jira permissions. The app adds no new access
  paths and cannot make an issue visible to someone who could not already see it.
- **Us, the developer:** only if you send us information while asking for support. We cannot
  read your Jira data otherwise.
- **Atlassian**, as the platform operator, under their own privacy policy.

## Permissions the app requests

| Permission | Why |
|---|---|
| `storage:app` | To store your option hierarchies |
| `read:jira-work` | To list which Deep Cascade fields exist, so each can be given its own hierarchy. Used solely to read field definitions — never issue content |

## Retention and deletion

Data persists while the app is installed. **Uninstalling the app removes its stored option
hierarchies.** Values already saved on issues remain part of your Jira data and are yours to
manage.

To delete a hierarchy at any time without uninstalling: Apps → Deep Cascade → Clear tree.

## Export

Your hierarchies can be exported to CSV at any time from the app's admin page. Your data is
never trapped in the app.

## Sub-processors

None. The app uses no third-party services.

## Changes

Material changes to this policy will be reflected in the "last updated" date above and noted
on the app's Marketplace listing.

## Contact

hariharanm.ind@gmail.com
