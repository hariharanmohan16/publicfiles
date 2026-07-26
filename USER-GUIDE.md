# Deep Cascade — User Guide

Multi-level cascading select fields for Jira Cloud.

---

## 1. Adding the field to your project

**This is the step most people get stuck on**, because Jira has two different field systems and
neither is obvious. Follow the path that matches your project type.

To check which you have: open the project, and look at the bottom of the left sidebar — it says
either "team-managed" or "company-managed".

### Team-managed projects

Three steps, in this order:

1. **Create the global field.** Jira Settings → Issues → Custom fields → **Create custom field**.
   Choose **Deep Cascade** from the type list (check the **Advanced** tab if it isn't in the
   main list). Give it a name — `Cost Centre`, `Product Line`, whatever fits.
2. **Add it to your project.** Project settings → **Fields** → **Add field** → pick the field
   you just created.
3. **Add it to your work types.** Project settings → **Work types** → select the work type
   (Task, Story…) → find the field in the panel on the right → add it → **Save changes**.

### Company-managed projects

1. Jira Settings → Issues → Custom fields → **Create custom field** → **Deep Cascade**
2. When prompted, associate the field with the screens you want it to appear on
3. Confirm the screens are used by your project's screen scheme

> **If the field type isn't in the list**, wait about five minutes and reload. Newly installed
> apps take a few minutes to register their field types.

---

## 2. Loading your hierarchy

Go to **Apps → Deep Cascade**.

### CSV format

One row per complete path. The first row names your levels — these become the dropdown labels.

```csv
Region,Country,City
Asia,India,Bengaluru
Asia,India,Chennai
Asia,Japan,Tokyo
Europe,France,Paris
```

**You do not need to de-duplicate.** "Asia" and "India" repeat above and collapse into single
options automatically. Export from wherever your hierarchy lives today and import it unchanged.

- 2 to 6 levels
- Values containing commas should be quoted: `"Bengaluru, Karnataka"`
- Any language and punctuation is fine

### Importing

Paste your CSV and click **Import pasted CSV**. Progress is shown as it runs — a 50,000-row
file takes about a minute.

**Importing replaces the existing tree.** Export first if you want a backup.

### Rows that don't fit

A row with a gap — a value at level 3 but nothing at level 2 — can't be placed in a hierarchy.
Those rows are reported by number and skipped; everything valid still imports:

```
Row 2: "Bengaluru" in City has an empty parent level.
```

---

## 3. Using the field

On an issue, click the field. Pick a value at the first level, and the next dropdown appears
with only that branch's options. Continue to the depth you need.

You don't have to go all the way down — a partial path like `Asia > India` saves fine if that's
the right level of detail.

Re-opening a field that already has a value pre-selects the saved path, so you can change one
level without re-picking everything.

If the saved value no longer exists — because the tree was re-imported and something was
renamed — you'll see a warning naming the old value, and can pick a replacement.

---

## 4. Searching with JQL

**Exact path match:**

```jql
"Cost Centre" = "Asia > India > Bengaluru"
```

**Issues with or without a value:**

```jql
"Cost Centre" IS NOT EMPTY
"Cost Centre" IS EMPTY
```

**Several values at once:**

```jql
"Cost Centre" IN ("Asia > India > Bengaluru", "Asia > Japan > Tokyo")
```

### Known limitation

Partial matching (`~`) is **not supported**. Jira does not allow the "contains" operator on
this field type, so you cannot filter for "everything under Asia" in a single clause.

Workaround: list the paths explicitly with `IN`, or save a filter.

If per-level filtering is important to your team, get in touch — demand shapes what gets built.

---

## 5. Exporting

**Apps → Deep Cascade → Export to CSV.**

Export reproduces your tree exactly, in the same format used for import. Use it to back up
before re-importing, to move a hierarchy between Jira sites, or simply to leave — your data is
never trapped in the app.

---

## 6. Troubleshooting

**The field type isn't in the list when creating a custom field.**
Wait five minutes and reload. Registration isn't instant after installation.

**The field shows "No option tree has been imported yet."**
Nobody has loaded a hierarchy. Go to Apps → Deep Cascade and import a CSV.

**The field appears but no dropdown options show.**
The tree imported but is empty, or contains only one level with no children. Check the option
count on the admin page.

**Import stopped partway.**
Import is resumable — run it again. It clears and rewrites from scratch, so a partial state
won't corrupt anything.

**Dropdowns are slow to appear the first time.**
Apps go to sleep when idle and take about a second to wake. Subsequent interactions are fast.

---

## 7. Data and privacy

- Your option tree and the selected values are stored in Atlassian's Forge storage, inside your
  own Jira instance
- No data is sent to any third-party server — the app makes no external network calls
- Uninstalling removes the app's stored data

---

## Support

Questions, bugs, or feature requests: [support email/URL].

We aim to reply within one working day.
