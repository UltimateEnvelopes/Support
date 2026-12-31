---
layout: single
title: 'Moving to the Add-on <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>'
description: "Bring an older UE sheet to the add-on: keep using the same sheet, or import it into a new one."
permalink: /ue26/move-to-addon/
toc: true
toc_label: "On This Page"
---

Older UE sheets were copies that carried their own script. The add-on replaces that script, so your sheet gets updates on its own from now on. **The add-on is a free upgrade** for everyone who already bought Ultimate Envelopes.

There are two ways to move. Both keep all of your envelopes, budgets and history.

| | Keep your sheet | Start a new sheet |
|---|---|---|
| **Best for** | Most people | A clean start, or a sheet you've changed a lot |
| **Your data** | Stays where it is | Imported from your old sheet, which isn't changed |
| **Your own tabs and changes** | Kept | Not copied |
| **Tiller** | Stays connected | Connect Tiller to the new sheet first |

---

## Option 1: Keep Your Sheet (Recommended)

1. [Install the add-on](/ue26/getting-started/#step-1-install-the-add-on).
2. Open your older UE sheet and refresh the page.
3. Open **Extensions → Ultimate Envelopes**.
4. If you see **⚠️ Turn Off Old Sheet Code**, follow [the steps below](#turn-off-the-old-sheet-code). If you don't, your sheet hands over to the add-on by itself. Go to the next step.
5. Run **Extensions → Ultimate Envelopes → Setup & Verify Sheet**. It checks your tabs and adds anything that's missing.
6. Open **UE Tools → Update Templates** to bring your tabs up to the latest version. See [UE Tools](/ue26/ue-tools/#update-templates).

Don't use the old **Ultimate Envelopes** menu from your sheet's script any more. Everything is now under **Extensions → Ultimate Envelopes**.
{: .notice--warning}

### Turn Off the Old Sheet Code

Your sheet's own script and the add-on would both react when the sheet opens and when you edit it. Until you turn the old code off, the add-on leaves that work to it.

1. Click **⚠️ Turn Off Old Sheet Code** in the menu. A window shows a few lines of code.
2. Click **Copy code**.
3. Open **Extensions → Apps Script**.
4. Click **+** next to **Files**, choose **Script**, and name it **Turn off old UE**.
5. Replace what's in the new file with the code you copied, then save (**⌘S** or **Ctrl+S**).
6. Close the Apps Script tab, go back to the sheet, and click **Done**.

{% include figure image_path="/assets/images/addon-old-code.png" alt="Turn off the old sheet code window, with four numbered steps, a box of code, and Copy code, Not now and Done buttons" caption="Turn Off Old Sheet Code" %}

This doesn't delete anything. It replaces the old script's open and edit actions with empty ones. To undo it, delete the **Turn off old UE** file.
{: .notice}

---

## Option 2: Start a New Sheet

1. [Install the add-on and set up a new sheet](/ue26/getting-started/).
2. If you use Tiller, connect the **new** sheet to Tiller Money Feeds and fill it first. This keeps transactions from being duplicated.
3. In the Startup Wizard, choose **Upgrade from an older UE sheet**.
4. Click **Choose spreadsheet…** and pick your older UE sheet.
5. Follow the wizard. See [Upgrade from an Older UE Sheet](/ue26/startup-wizard/#upgrade-from-an-older-ue-sheet) for each step.

Your old sheet isn't changed. Keep it as a backup, or delete it once you're happy with the new one.

---

## Not Ready to Move?

Your older sheet keeps working as it is. Its documentation is in the [documentation archive](/archive/ue2026/).

---

## The Companion App

The [Companion App](/ue26/companion-app/) works with either sheet. If you started a new sheet, open the Companion's **Settings → Sheet Connection** and choose the new one.

**Set up your own copy of the Companion App?** You can stop using it. Open [ultimateenvelopes.com/app](https://www.ultimateenvelopes.com/app) instead and connect the same budget sheet. See [Getting Started](/ue26/companion-setup/).
