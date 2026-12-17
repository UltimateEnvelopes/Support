---
layout: single
title: 'UE Tools <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>'
description: "Check your sheet, add and update templates, archive or delete tabs, change the theme, and run maintenance and setup."
permalink: /ue26/ue-tools/
toc: true
toc_label: "On This Page"
---

**UE Tools** keeps your sheet healthy and up to date. Open it from **Extensions → Ultimate Envelopes → UE Tools**. It's one window with a tab for each job.

| Tab | Use it to… |
|---|---|
| [Status](#status) | See which tabs you have and which are missing |
| [Get Templates](#get-templates) | Add tabs, such as optional extras |
| [Update Templates](#update-templates) | Bring your tabs up to the latest version |
| [Archive or Delete](#archive-or-delete) | Tidy up tabs you don't need |
| [Theme](#theme) | Change the Envelope tab's colors |
| [Maintenance](#maintenance) | Fix dropdowns or formulas, unhide tabs, or start over |
| [Setup](#setup) | Open the Startup Wizard and other setup tools |

---

## Status

Lists the tabs Ultimate Envelopes needs (**Required**) and the extras you can add (**Optional**), with a ✔ for each one you have.

- Click **Get Templates** to add anything that's missing.
- Click **Check again** after making changes.

{% include figure image_path="/assets/images/addon-ue-tools-status.png" alt="UE Tools window on the Status tab, listing required and optional tabs with check marks" caption="UE Tools: Status" %}

---

## Get Templates

Adds tabs to your sheet.

1. Tick the tabs you want.
2. Click **Add templates**.

If you tick a tab you already have, it's backed up as a hidden **Archive** copy and then rebuilt.

{% include figure image_path="/assets/images/addon-ue-tools-get.png" alt="UE Tools window on the Get Templates tab, with a checklist of tabs and an Add templates button" caption="UE Tools: Get Templates" %}

---

## Update Templates

When a new version of a tab is available, Ultimate Envelopes tells you with a message when the sheet opens. This tab shows each tab's version (**Yours** and **Latest**) and what an update will do.

- **Quick update** rewrites only the formulas and text that changed. Your layout, theme and choices stay.
- **Rebuild** means the tab's layout changed. The tab is rebuilt and the old one is kept as a hidden **Archive** copy.

1. Tick the tabs to update. Tabs with an update are ticked for you.
2. Click **Update selected**.

**Your data is never rebuilt.** Categories, Transactions, Accounts, Balance History and Funding Transactions are left as they are.
{: .notice--info}

Something look wrong on a tab that's up to date? Tick it anyway and choose **Rebuild selected tabs completely** to repair it. **Check formulas** looks for formulas that are broken without changing anything.

---

## Archive or Delete

Tidy up tabs you don't need.

1. For each tab, choose **Keep**, **Archive** or **Delete**. An archived tab becomes a hidden backup named **Archive: …**.
2. Old archived copies are listed under **Archived copies**, where you can delete them.
3. Click **Review**, check the list, and confirm.

Deleted tabs can only be brought back with **File → Version history** in Google Sheets.
{: .notice--warning}

---

## Theme

Pick a color theme for the Envelope tab and click **Apply**. Choose **UE Original** to go back to the standard look.

{% include figure image_path="/assets/images/addon-ue-tools-theme.png" alt="UE Tools window on the Theme tab, showing color theme choices and an Apply button" caption="UE Tools: Theme" %}

Themes change the Envelope tab's colors only. The [Companion App](/ue26/companion-settings/) has its own color and dark mode settings.

---

## Maintenance

Fixes for when something on the sheet looks wrong. They're safe to run any time.

- **Refresh data validation** puts back the dropdowns and checkboxes on every UE tab, such as the Category and Account pickers.
- **Refresh formulas** re-enters every formula so Google recalculates it. Try this when numbers look stuck. It can take a minute on a big sheet.
- **Unhide all tabs** shows every hidden tab, including archived copies and the working tabs UE keeps out of the way.

**Reset all sheets** (under **Danger zone**) deletes every tab except Log and Read Me First, so you can start over. Your data goes with them. Only Google Sheets version history can bring them back.
{: .notice--danger}

{% include figure image_path="/assets/images/addon-ue-tools-maintenance.png" alt="UE Tools window on the Maintenance tab, with Refresh data validation, Refresh formulas, Unhide all tabs and a Danger zone with Reset" caption="UE Tools: Maintenance" %}

---

## Setup

Set up the sheet or bring in data. Each one opens in its own window.

- **Setup wizard**: start fresh, upgrade from an older UE sheet, import from Tiller Foundation, or try it with sample data. See [Startup Wizard](/ue26/startup-wizard/).
- **Set starting payday amount**: add what's already in your bank accounts to your envelopes. See [Starting Balance](/ue26/starting-balance/).
- **Setup & verify sheet**: checks the required tabs, formulas, dropdowns and cell references, and fixes anything that's missing.
- **Install Tiller Money Feeds**: Tiller brings your bank transactions and balances into the sheet automatically.
