---
layout: single
title: "Settings Tab"
description: "Colors, text size, starting tab, recurring transactions, merchant logos, and your sheet connection."
permalink: /ue26/companion-settings/
toc: true
toc_label: "On This Page"
---

Make the app look and work the way you like. Settings live in two places:

- **The Settings tab** (this page) for app-wide choices: colors, text size, which tab opens first, which features you use, and your sheet connection.
- **Each tab's own settings** for what that screen shows. Tap the tab again in the tab bar to show its tools row, then **Settings**. See [Envelope Settings](/ue26/companion-envelopes/#envelope-settings) and [Balance Settings](/ue26/companion-balances/#balance-settings).

---

## App Settings

Tap **Settings** at the right end of the tab bar.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-settings-tab.jpg" alt="Settings tab with palette, theme, and font size icons at the top, then Starting Tab, Transaction Record Limit, Recurring Transactions (open, with the Automatic Tags and Expected Transactions switches), Merchant Logos, Sheet Connection, and the cache date at the bottom" caption="The Settings tab" %}

The three icons at the top right of the Settings card:

| Icon | What it does |
|---|---|
| **Palette** | Pick the accent color used for buttons and highlights. |
| **Sun** (Theme) | **Light Mode**, **Dark Mode**, or **System** (follows your phone or computer's setting and switches automatically). |
| **AA** (Font size) | **Small**, **Default**, **Large**, or **Extra Large**. Everything grows with it: text, icons and buttons. |

Each of these is saved **separately for phones and for larger screens** (tablets and computers), so you can use large text or dark mode on your phone without changing your computer.

Below them:

| Setting | What it does |
|---|---|
| **Starting Tab** | The tab the app opens to: **Insights**, **Envelopes**, **Balances**, **Transactions**, or **Payday**. |
| **Transaction Record Limit** | How many recent transactions the app loads: **1000**, **2500**, or **5000**. Higher shows more history but loads more slowly. |
| **Recurring Transactions** | Turn [recurring transactions](/ue26/companion-recurring/) on or off. Open it for **Automatic Tags** and **Expected Transactions**. See [Turn Features On or Off](#turn-features-on-or-off). |
| **Merchant Logos** | Show or hide logos. Open it for **Update Logos**, where you add logos for merchants that don't have one yet, and see, edit or delete the rules you've made. See [Merchant Logos](#merchant-logos) below. |
| **Sheet Connection** | The name of your connected sheet. Open it to see which sheet the app is connected to, the Google account you're signed in with, and your **License**: your trial days left, or that you've bought it. Tap **Change Connected Sheet** to switch to a different one, or **Buy or check purchase** during your trial. |
| **Cache last updated** | At the bottom left: when the app last read your sheet fresh. See [How the App Loads Your Data](#how-the-app-loads-your-data). |

**To open a setting that has an arrow** (<i class="fas fa-chevron-down" aria-hidden="true"></i>), tap its name. Tap the <i class="fas fa-circle-info" aria-hidden="true"></i> next to a setting to see what it does.

The settings in this list are the same on every device you use.

Looking for help or the Tiller shortcut? They're in the **ⓘ** menu at the bottom right of the footer (**Help & Docs** and **Open Tiller**), on every tab except Settings. See [Help Inside the App](/ue26/companion-app/#help-inside-the-app-now-available).
{: .notice--info}

<div class="screenshot-grid">
{% include figure class="phone-screenshot" image_path="/assets/images/companion-settings-accent-color.jpg" alt="Settings tab with the palette icon at the top highlighted and labeled Accent color" caption="Tap the palette to change the accent color" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-dark-mode.jpg" alt="Companion app in dark mode" caption="Dark Mode works across all tabs" %}
</div>

---

## Turn Features On or Off <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27.1</span>
{: #turn-features-on-or-off}

Don't need something? Switch it off in **Settings**. Everything is on to start, and you can change your mind at any time.

| Switch | When it's off |
|---|---|
| **Recurring Transactions** | No suggestions, no tags on new charges, no expected charges and no **Recurring** button. The two switches under it are hidden too. |
| **Automatic Tags** | New charges that match your recurring items aren't tagged in your sheet. They still show under their item. |
| **Expected Transactions** | No upcoming or late charges on the Transactions tab, and no **Upcoming Recurring** card on Insights. |
| **Merchant Logos** | Names only, with no logos. The app stops asking Google for them. |

**Automatic Tags** and **Expected Transactions** are under **Recurring Transactions**. Tap its name to see them.

Turning a switch off doesn't delete anything. Your recurring items, the tags already in your sheet and your logo rules are all kept.

- **Automatic Tags back on:** the app tags the charges that came in while it was off.
- **Expected Transactions back on:** the **Expected** filter on the Transactions tab is turned on for you, so the charges show right away.

---

## How the App Loads Your Data
{: #how-the-app-loads-your-data}

The app opens quickly by showing the data it saved on your device last time, then checks your sheet for anything newer. What happens depends on how old that data is:

| Your data was last read from the sheet | What you see |
|---|---|
| **Less than 30 minutes ago** | Your data appears straight away, with a green **Viewing recent cached data** message at the bottom. Nothing is reloaded. |
| **30 minutes to a day ago** | Your data appears straight away, with **Showing cached data - refreshing…** at the bottom while the app reads your sheet. Each screen updates as the new numbers arrive, then the message says **Up to date**. |
| **More than a day ago**, or this device hasn't opened the app before | **Loading data…** while the app reads your sheet. |

The age comes from **Cache last updated** at the bottom of the Settings tab: the last time the app read your sheet fresh, from any of your devices. Each phone or computer keeps its own copy of what it showed you, so if another device has read newer data since, yours refreshes in the background.

**What loads first.** Envelopes, Balances, your newest 500 transactions and Payday load first, so every tab opens quickly. The rest of your transactions (up to your **Transaction Record Limit**) follow, with **Loading older transactions…** at the bottom of the screen.

**Refresh button.** The ↻ button at the bottom left always reloads everything fresh from your sheet. Use it after you've changed your sheet directly.

**Changing the month.** The app reloads that month's data. Payday shows **Loading Payday data…** until the new month's numbers are in.

The saved copy is kept in your browser on each device. Private windows, and browsers set to block site data, don't keep it, so the app reads your sheet each time you open it there.
{: .notice--info}

---

## Merchant Logos <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #merchant-logos}

The app shows a logo next to transactions from merchants it recognizes. Teach it the ones it's missing by matching each merchant to its website, and manage the matches (rules) you've already made. Prefer no logos? Turn **Merchant Logos** off.

On the **Settings** tab, tap **Merchant Logos** to open it, then tap **Update Logos** to open the **Merchant Logos** screen. It has two tabs: **New Merchants** and **Your Rules**.

### New Merchants
{: #new-merchants}

Your most frequent merchants that don't have a logo yet (up to 20, each with at least 2 transactions).

1. For each merchant, either:
   - **Type its website** (for example, `thefreshmarket.com`). Its logo appears next to the name so you can check it's right.
   - Tap the crossed-out eye (<i class="fas fa-eye-slash" aria-hidden="true"></i>) for merchants that don't need a logo. They won't be suggested again. Tap it again to undo.
2. Tap **Save Selected** at the bottom. **Clear** empties what you've typed and undoes any hides you haven't saved.

Tap **N transactions** under a merchant to see its transactions before you decide.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-merchant-mappings.jpg" alt="The Merchant Logos screen on the New Merchants tab: fresh market with thefreshmarket.com typed and its logo showing, acme corp payroll hidden, and Save Selected and Clear at the bottom" caption="Type a website to add a logo, or hide it" %}

When every frequent merchant has a logo or has been hidden, New Merchants says you're all caught up, and the window opens on **Your Rules**.

### Add a Rule Yourself
{: #add-a-rule}

Don't see a merchant? Add it yourself:

1. On **Your Rules**, tap **+** next to the search. (On **New Merchants**, tap **Add it yourself** under the list.)
2. Under **When a transaction says**, type a keyword from the transaction description, for example `starbucks`.
3. Under **Show the logo from**, type the website, for example `starbucks.com`.
4. Tap **Add**. It's saved straight away.

- As you type the keyword, **Matches N transactions** shows how many transactions it would cover. Tap it to see them.
- Type `ignore` as the website to show no logo for that merchant.
- Keywords need at least 3 characters.

### Your Rules
{: #your-rules}

Every rule you've saved, A to Z, each with its logo, website and how many of your transactions it matches.

- **See the matches:** tap **N transactions** to list them under the rule (newest first).
- **Edit:** tap the pencil to change the keywords or website, then the check mark to save.
- **Delete:** tap the trash can, then confirm.
- **Search** for a rule, **filter** to **All**, **With logo** or **Ignored** (rules that hide a logo), and **sort** by **A–Z**, **Newest** or **Most used** (most matching transactions first). On a phone, tap the search, filter and sort icons above the list to open them.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-merchant-rules.jpg" alt="Your Rules tab listing rules with logos and transaction counts; the heb, h-e-b rule is open showing its three transactions" caption="Your Rules, with one rule's transactions open" %}

### How Keywords Match
{: #how-keywords-match}

A rule matches a transaction when one of its keywords appears in the description **as whole words**. Capital letters and punctuation don't matter.

| Keyword | Matches | Doesn't match |
|---|---|---|
| `heb` | HEB #123, H-E-B #456 | HEBREW BOOKS, THEBURGER |
| `att` | AT&T BILL PAYMENT | SEATTLE, MATT'S BARBER |
| `target` | TARGET00012345, TARGET.COM | TARGETED ADS |

Store numbers stuck to a name still match. You don't need wildcards: `*heb*` works the same as `heb`. To match several spellings with one rule, separate them with commas, for example `heb, h-e-b`. When more than one rule matches, the longest keyword wins.

Your rules are saved in a **MerchantMappings** tab in your budget sheet (columns: Keyword, Domain, Date Added). You can also edit or delete rows there directly.
{: .notice--info}
