---
layout: single
title: "Startup Wizard"
description: "Set up your sheet: start fresh, upgrade from an older UE sheet, import from Tiller, or try sample data."
permalink: /ue26/startup-wizard/
toc: true
toc_label: "On This Page"
---

The Startup Wizard gets your sheet ready. It opens on its own when [setup](/ue26/getting-started/#step-2-set-up-a-sheet) finishes. Pick the option on the left that matches where you're starting from. Each one is explained below.

{% include figure image_path="/assets/images/addon-wizard.png" alt="Set up Ultimate Envelopes window with options Start fresh, Upgrade from an older UE sheet, Import from a Tiller Foundation sheet, and optional Set starting payday amount and Try it with sample data" caption="The Startup Wizard" %}

| If you… | Choose |
|---|---|
| Are new to UE and want an empty sheet | Start fresh |
| Used an earlier version of UE | Upgrade from an older UE sheet |
| Use the Tiller Foundation Template today | Import from a Tiller Foundation sheet |
| Need your envelopes to match what's in your bank today | Set starting payday amount |
| Want to try UE before entering your own numbers | Try it with sample data |

**Need the wizard again later?** Open **Extensions → Ultimate Envelopes → UE Tools**, go to the **Setup** tab, and click **Open** next to **Setup wizard**.
{: .notice--info}

---

## Start Fresh

A blank slate: no envelopes, no transactions and no account balances.

1. Choose **Start fresh**.
2. Click **Start fresh**. It clears any funding amounts on the Envelope tab and sets today as your funding date.

Then:

1. **Install Tiller Money Feeds** (optional) to bring in your bank transactions automatically. You can also enter or import transactions yourself.
2. **Create your envelopes.** These are the categories you budget for.
3. **Categorize your transactions.**
4. **Fund your envelopes** with **Payday → Fund Envelopes**.

---

## Upgrade from an Older UE Sheet

Bring your envelopes and history forward from an earlier Ultimate Envelopes sheet into this one. **Your older sheet isn't changed.** The wizard only reads from it.

Want to keep using your UE 2026 sheet instead of starting a new one? See [Moving from UE 2026](/ue26/move-to-addon/).
{: .notice}

### Step 1: Connect Tiller first

Connect this new sheet to Tiller and fill it before importing. This keeps transactions from being duplicated. Skip this step if you don't use Tiller.

1. Install **Tiller Money Feeds** if you haven't already.
2. Open **Extensions → Tiller Money Feeds** and link your bank accounts to this spreadsheet.
3. Use Tiller's **Fill** to pull in your latest transactions.
4. Back in the wizard, click **Continue →**.

### Step 2: Import your data

1. Click **Choose spreadsheet…** and pick your older UE sheet in Google's file picker. The wizard checks what it has before anything is imported.
2. Check the list. These are always imported:
   - Categories
   - Transactions
   - Funding Transactions
   - Balance History
   - Accounts

   If your older sheet has **Merchant Logos**, you can bring that too.
3. Leave **Back up this sheet's tabs first** ticked. It saves hidden copies of this sheet's tabs before they're replaced.
4. Click **Import data** and wait for every step to finish.

The file picker gives Ultimate Envelopes access to **only the sheet you pick**, and only to read from it.
{: .notice--info}

---

## Import from a Tiller Foundation Sheet

Switching from the Tiller Foundation Template? This copies your data into UE. **Your Tiller sheet isn't changed.**

1. Choose **Import from a Tiller Foundation sheet**.
2. Click **Choose spreadsheet…** and pick your Tiller Foundation sheet.
3. Click **Import data**.

The wizard copies:

- Categories
- Transactions
- Balance History
- Accounts

---

## Set Starting Payday Amount

Puts the money already in your bank account into your envelopes, so your envelope total matches your bank balance. Do it once, after your transactions are categorized and before you fund your envelopes for the first time.

See [Setting Your Starting Balance](/ue26/starting-balance/) for the full walkthrough.

---

## Try It with Sample Data

See how Ultimate Envelopes works before using your own money. The wizard saves hidden copies of your current tabs, then fills them with a few months of sample data: a sample household with accounts, envelopes, two paycheck templates, transactions and funding.

1. Choose **Try it with sample data**, then click **Load sample data**.
2. Wait for each step to finish, then click **Close**.

When you're ready to use your own numbers, run the wizard again and choose **Start fresh**, **Upgrade** or **Import from Tiller**.

---

## Troubleshooting

- **The wizard didn't open.** Open **UE Tools → Setup** and click **Open** next to **Setup wizard**. If the menu only shows **Setup & Verify Sheet**, run that first.
- **An import stopped partway.** Run the wizard again and choose the same option. If you left the backup ticked, your earlier copies are saved as hidden tabs. Show them with **UE Tools → Maintenance → Unhide all tabs**.
- **My older sheet isn't in the file picker.** The picker shows Google Sheets in your Drive and shared drives. Use the search box, or check that you're signed in to the Google account that owns the sheet.
- **Still stuck?** Email [support@ultimateenvelopes.com](mailto:support@ultimateenvelopes.com).
