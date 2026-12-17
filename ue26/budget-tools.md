---
layout: single
title: 'Budget Tools'
description: "Set budgets and funding templates by month, keep their history, edit envelope details, and use as many templates as you like."
permalink: /ue26/budget-tools/
toc: true
toc_label: "On This Page"
---

Budget Tools let your budgets and funding templates change over time without losing what they were before. Raise a budget starting in March and January and February keep their old amounts. You can also keep as many funding templates as you like.

Everything is saved on one tab, **Budget History**, and you edit it in the **Payday & Budgets** window. You don't type budgets or template amounts into the Categories sheet any more.

<div class="notice--warning" markdown="1">
**Before you start: migrate your Categories sheet.** Budget Tools only work after a one-time migration that copies your budgets and templates into Budget History. **[Migrate Your Categories Sheet →](#migrate-your-categories-sheet-one-time)**

Migrating is optional. If you don't, the Sheet and the Companion App keep working as they do today, but you won't get all of the features. Without it:

- Budgets stay as one column per month on Categories, so they keep piling up over the years.
- You're limited to four funding templates, and their amounts have no history: changing one changes it for every month.
- No **Budgets**, **Funding Templates** or **Budget Settings** in the Payday menu, and no **Add Envelope**.
- In the Companion App: no **Budget & Templates** section in envelope details, and Payday is limited to the four templates, with no new, retired or deleted templates.

**Once you've migrated, manage budgets and funding templates only with Budget Tools.** The budget and template amounts on Categories become read-only and fill in from Budget History, so anything typed there is replaced. Change them with:

- [Budgets](#budgets) and [Funding Templates](#funding-templates) in the Payday menu
- [Budget & Templates](/ue26/companion-envelopes/#budget--templates) in the Companion App
</div>

---

## What Changes

- **Your Categories sheet keeps its layout.** Every column stays where it is, so your formulas, reports and Tiller tools keep working.
- **The funding template columns and monthly budget columns become read-only.** They fill in automatically from Budget History, and they're shaded so you can tell at a glance.
- **Budget History** records each change with the month it starts. The newest entry on or before a month is the one that applies.
- **More than four templates.** The Sheet still shows four templates on Categories and the Envelope tab. You choose which four. Payday and the Companion App can use all of them.

### What you can edit on Categories after migrating

| Columns | | How to change them |
|---|---|---|
| **A–I**: Category, Group, Type, Hide From Reports, Funding Account, Hide From Funding, Favorite, Sweep, Savings Target | ✏️ **Editable** | Type in the sheet, or use [Envelope details](#envelope-details) |
| **N**: Emoji | ✏️ **Editable** | Type in the sheet, or use Envelope details |
| **J1–M1**: the four template names (header row only) | ✏️ **Editable** | Pick a template from each header's dropdown |
| **J–M**, row 2 down: template amounts | 🔒 **Read-only** (shaded) | Payday → Funding Templates, or the Companion App |
| **O onward**: monthly budget columns | 🔒 **Read-only** (shaded) | Payday → Budgets, or the Companion App |

The read-only columns are shaded so they're easy to spot. They're formulas that fill in from Budget History, so anything typed there is replaced the next time they refresh.
{: .notice--info}

{% include figure image_path="/assets/images/sheet-categories-read-only.png" alt="Categories sheet after migrating: filter buttons on Category through Savings Target, dropdown arrows on the Paycheck 1 to Template 4 headers, and the template and Sep 2026 onward budget columns shaded" caption="After migrating, the template and monthly budget columns are shaded and fill in automatically. Each template header is a dropdown" %}

---

## Migrate Your Categories Sheet (One Time)

Before you can use Budget Tools, move your existing budgets and templates into Budget History.

1. Open **Extensions → Ultimate Envelopes → Budget Tools → Migrate Categories Sheet**.
2. Choose where the Categories sheet is:
   - **In this spreadsheet** (most people), or
   - **In a different spreadsheet**, then pick it in Google's file picker. The add-on only gets access to that one file.
3. Pick the tab you want to migrate from. Usually that's **Categories**.
4. Click **Migrate** and wait for it to finish.
5. When it says **Categories migrated**, click the button to open **Budgets**, or close the window.

Your current Categories sheet is backed up before anything changes. The migration copies your funding template amounts and monthly budgets into Budget History, then turns those columns on Categories into read-only formulas.
{: .notice--info}

After migrating, the **Budget Tools** menu goes away, and the **Payday** menu gets **Budgets**, **Funding Templates** and **Budget Settings**. **Add Envelope** appears in the main menu.

Use the latest version of the [UE Companion App](/ue26/companion-app/) with a migrated sheet. It saves budget and template changes to Budget History for you.
{: .notice--warning}

---

## How Budget History Works

Each row on **Budget History** is one amount that starts in a given month:

| Category | Type | Template | Effective Month | Amount |
|---|---|---|---|---|
| Groceries | Budget | | Jan 2026 | 600 |
| Groceries | Budget | | Mar 2026 | 650 |
| Groceries | Funding | Paycheck 1 | Jan 2026 | 300 |

- **Type** is **Budget** for monthly budgets or **Funding** for funding templates.
- The amount stays in effect until a later row changes it. Here, Groceries is $600 for January and February, then $650 from March on.
- Setting an amount to **$0** only adds a row when it ends an earlier amount. If an envelope never had a budget, there's nothing to record.

You rarely need to open Budget History yourself. The Payday & Budgets window and the Companion App keep it up to date.
{: .notice}

---

## Budgets

See and change every envelope's monthly budget in one list.

1. Open **Payday → Budgets**.
2. Use the **‹ ›** arrows or the month box to pick the month the changes start. Earlier months stay as they were.
3. Enter **New Amount** for any envelope. **Current Budget** shows what applies in the month you picked.
4. Click **Save Changes**. Only the amounts you changed are written.

{% include figure image_path="/assets/images/addon-budgets.png" alt="Payday & Budgets window on the Budgets tab for January 2027, listing each envelope with its current budget and a New Amount box" caption="Budgets" %}

- A **⏱** next to an envelope means its budget changes again in a later month. Hover over it to see when.
- Tick **Show hidden** to include envelopes hidden from reports.

### Envelope Details

Hover over an envelope on the Budgets tab and click **✏️** to edit its details:

- **Funding Account**, **Group**, **Type**, **Savings Target** and **Emoji**
- Switches for **Favorite**, **Sweep**, **Hide From Funding** and **Hide From Reports**

The box at the bottom shows the envelope's budget and funding template amounts for the month you picked. Click **Edit Funding Templates →** to jump to that envelope's row on the Funding Templates tab.

{% include figure image_path="/assets/images/addon-envelope-details.png" alt="Envelope details for Groceries: Funding Account, Group, Type, Savings Target and Emoji, switches for Favorite, Sweep, Hide From Funding and Hide From Reports, and a Budget and Funding box with an Edit Funding Templates link" caption="Envelope details" %}

Click **Save details** to save, or **Cancel** (or press **Esc**) to close without saving.

---

## Funding Templates

See every envelope's amount for each template, side by side, with a **Total** row for each template.

1. Open **Payday → Funding Templates**.
2. Pick the month the changes start.
3. Change any amounts.
4. Click **Save Changes**.

{% include figure image_path="/assets/images/addon-funding-templates.png" alt="Payday & Budgets window on the Funding Templates tab, with Paycheck 1 and Paycheck 2 amounts for each envelope and a total for each template" caption="Funding Templates" %}

- **Add a template:** click **+ Add Template**, type its name, and click **Add** (or press **Enter**).
- **Rename a template:** click **✎** next to its name. The name changes everywhere, including the Categories header if it's one of your four.
- **Delete a template:** click **×** next to its name. Only templates with no amounts can be deleted.

You can also save the amounts on the Payday tab as a new template with **Save as template…**. See [Payday](/ue26/payday/).

---

## Choose Which Four Templates the Sheet Shows

The Sheet has four template columns on Categories, used by the Envelope tab and its template dropdown. On a migrated sheet, the **header cells of those four columns are dropdowns**. Pick any template there to show it in that column.

Swapping a template out of a column doesn't delete it. Its amounts stay in Budget History, and Payday and the Companion App can still use it.

---

## Budget Settings

Choose how many future months the budget columns on Categories (column O onward) show:

1. Open **Payday → Budget Settings**.
2. Pick the **Number of future months**: 3, 6, 9, 12, 18 or 24. The default is 12.
3. Click **Save**. The month columns on Categories update straight away.

The columns start one month before your budget month, so you can see last month alongside this one. The setting is saved on the **Budget History** tab (cell J1).
{: .notice--info}

### Fixing the read-only columns

If the shaded template or budget columns on Categories get typed over or stop filling in, open **Payday → Budget Settings** and click **Refresh Categories Columns**. It puts their formulas and shading back.

Typing into the shaded columns shows a warning, because anything you type there is replaced the next time they refresh. Use the Payday & Budgets window instead.
{: .notice--warning}

---

## Add Envelope

**Extensions → Ultimate Envelopes → Add Envelope** (after migrating) creates a new envelope with a form. Funding Account is a dropdown of your accounts. The envelope list refreshes automatically when you save.

---

## Emoji

Categories has an **Emoji** column. The Payday & Budgets window and the UE Companion App show each envelope's emoji in place of the envelope icon.
