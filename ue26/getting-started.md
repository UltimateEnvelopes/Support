---
layout: single
title: "Getting Started"
description: "Set up Ultimate Envelopes, from the Google Workspace Marketplace or from a copied sheet."
permalink: /ue26/getting-started/
toc: true
toc_label: "On This Page"
---

There are two ways to get Ultimate Envelopes. Follow the steps for yours:

- **Installed from the Google Workspace™ Marketplace?** Start with [Using the Marketplace Version](#marketplace-version).
- **Copied the sheet from your Gumroad receipt?** Go to [Using a Copied Sheet](#copied-sheet).

---

## Using the Marketplace Version {#marketplace-version}

This version adds Ultimate Envelopes to the **Extensions** menu in Google Sheets™ and builds your budget in a spreadsheet you own. There's no code to run.

### 1. Install It

1. Find **Ultimate Envelopes** in the Google Workspace™ Marketplace and click **Install**.
2. Choose your Google account, review the permissions, and click **Allow**.

### 2. Set Up a Spreadsheet

1. Open a blank spreadsheet. The quickest way is [sheets.new](https://sheets.new).
2. Choose **Extensions → Ultimate Envelopes → Setup & Verify Sheet**. If setup already started by itself, skip this step.
3. Wait a minute or two while it builds your budget tabs.

### 3. Choose How to Start

The Startup Wizard opens when setup finishes. To look around first, choose **Try it with sample data**, then click **Load sample data**. To begin your own budget, choose **Start fresh**. You can also bring in data from an older Ultimate Envelopes sheet or a Tiller Foundation sheet.

{% include figure image_path="/assets/images/addon-wizard.png" alt="Startup Wizard with options to start fresh, upgrade from an older sheet, import from Tiller, or try sample data" caption="The Startup Wizard" %}

### 4. Fund Your Envelopes

1. Choose **Extensions → Ultimate Envelopes → Payday → Fund Envelopes**.
2. Next to **Fill from**, pick a paycheck template such as **Paycheck 1**, or type your own amounts.
3. Check **Available to fund**, **This payday** and **Left after**.
4. Click **Fund**. Your new balances show on the **Envelope** tab. Made a mistake? Click **Undo** right after funding.

{% include figure image_path="/assets/images/addon-payday.png" alt="Payday window with a paycheck template filled in, funding totals, and an amount for each envelope" caption="Funding envelopes on payday" %}

### 5. Explore the Menu

Everything is in **Extensions → Ultimate Envelopes**:

| Menu item | What it does |
|---|---|
| **Refresh Envelope List** | Updates the list on the Envelope tab |
| **Payday** | Funds your envelopes |
| **UE Tools** | Adds and updates tabs, changes the theme, runs maintenance, and reopens the Startup Wizard |
| **Documentation** | Opens this help site beside your spreadsheet |
| **About** | Shows your version |

{% include figure image_path="/assets/images/addon-ue-tools-status.png" alt="UE Tools window on the Status tab, listing required and optional tabs with check marks" caption="UE Tools" %}

### What It Can Access

- **The spreadsheet you use it in**, and any file you choose yourself in the file picker. It can't open your other files.
- **Windows and a sidebar** inside Google Sheets™, such as Payday and the Startup Wizard.
- **Your email address**, for the [license check](/privacy/#license-check).

Need help? Email [support@ultimateenvelopes.com](mailto:support@ultimateenvelopes.com).

Google Sheets™ and Google Workspace™ are trademarks of Google LLC.
{: .notice}

---

## Using a Copied Sheet {#copied-sheet}

The rest of this page is for sheets copied from your Gumroad receipt.

The first time you open your copy, a **Read Me First** sheet walks you through a one-time script authorization. You must complete this before the [Startup Wizard](/ue26/startup-wizard/) will run.

## Step 1: Authorize the Script to Run (One-Time Only)

You must perform the following steps for Ultimate Envelopes to work properly.

## Step 2: Open Apps Script

Open the **Extensions → Apps Script** menu to enter the script editor, then select the top file named `RunFirst.gs`.

{% include figure image_path="/assets/images/getting-started-step2.jpg" alt="Extensions menu open, showing the Apps Script option" caption="Extensions → Apps Script" %}

## Step 3: Run the "runFirst" Function

{% include figure image_path="/assets/images/getting-started-step3.jpg" alt="Apps Script editor showing the Run button and the runFirst function" caption="Run the runFirst function" %}

## Step 4: Authorize the Script to Run

You'll see the following prompt.

{% include figure image_path="/assets/images/getting-started-step4.jpg" alt="Authorization required prompt with Review Permissions and Cancel buttons" caption="Authorization required" %}

## Step 5: Click the Link at the Bottom of the Pop-Up

It says "unsafe," but it's safe — this warning appears because the script isn't published on the Google Marketplace, not because of any actual risk.

{% include figure image_path="/assets/images/getting-started-step5.jpg" alt="Google unverified app warning with the Go to Copy of Envelope (unsafe) link highlighted" caption="Click the \"Go to... (unsafe)\" link" %}

## Step 6: Choose the Account You Want to Authorize

Then click **Authorize**.

{% include figure image_path="/assets/images/getting-started-step6.jpg" alt="Google account picker to authorize the script" caption="Choose an account" %}

## Step 7: After the Script Is Done Running

Refresh your sheet and the Startup Wizard will run.

---

**Note:** After the script runs, it will hide this Read Me First sheet.
