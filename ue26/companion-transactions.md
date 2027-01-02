---
layout: single
title: "Transactions Tab"
description: "Add, search, filter, and edit transactions."
permalink: /ue26/companion-transactions/
toc: true
toc_label: "On This Page"
---

Add, find, and categorize transactions without opening Google Sheets.

---

## Your Transactions <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #your-transactions}

The list starts with your newest transactions. Each day has a heading with its date and total, and a small count circle for each type of transaction that day: expenses, income and transfers. Months are separated by a banner showing the month's total; tap a banner to fold that month. Scroll down for older months.

Each transaction shows:

- The merchant's logo and description
- The amount. Money coming in has a green strip: **Income** for money into an Income envelope (such as a paycheck), **Deposit** for anything else (refunds, credits, or money not categorized yet)
- Its envelope, shown as a pill (tap it to change the envelope)
- The account it came from

Within a day, deposits come first, then purchases, then transfers.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-transactions-list.jpg" alt="Transactions grouped by date with daily totals, each showing a merchant logo, description, amount, envelope pill, and account" caption="Transactions grouped by day" %}

**The date strip** at the top shows a week at a time, with a dot under each date for each type of transaction on it. Tap a date to jump to it, or use the arrows for the week before or after. Tap the month above it to pick another month, or **Today** to come back.

The bar at the bottom shows how many transactions are loaded and the date range they cover. To load more history, raise the **Transaction Record Limit** on the [Settings tab](/ue26/companion-settings/).

The amber number on the **Transactions** tab is how many transactions still need an envelope.
{: .notice--info}

---

## The Toolbar <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #the-transactions-menu}

One row at the top of the list holds everything you need, from left to right:

| Control | What it does |
|---|---|
| **＋** | Add a transaction. |
| **View** | Choose **Month**, **Week**, **Day** or **Table**. See [Views](#views). |
| **All** / **Uncategorized** | Show every transaction, or only the ones that still need an envelope. The number on Uncategorized is how many are left. |
| **Filter** | Choose which types of transaction to show. See [Filter by Type](#filter-by-type). |
| **Sort** | Newest first or oldest first. See [Sort Order](#sort-order). |
| **Recurring** | Open [Recurring Transactions](/ue26/companion-recurring/). A dot means there are new suggestions. |
| **Search** | Type to find transactions, with **Advanced** for more filters. On a phone, tap the magnifying glass first. See [Search and Filter](#search-and-filter). |

On a narrow phone, buttons that don't fit are tucked behind **⋯**. Tap it to see them. A dot on it means one of them has something new.

---

## Add a Transaction

1. Tap **＋** at the start of the toolbar.
2. Fill in the date, description, amount, envelope, and account. Add **Tags** if you like: your most-used tags are listed, and **More** lets you search for one or add a new one.
3. Tap **Add Transaction**. It shows in the list right away and saves to your Google Sheet in the background.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-add-transaction.jpg" alt="Add Transaction form with Date, Description, Amount, Envelope, Account and Tags" caption="Adding a transaction" %}

---

## Categorize Transactions <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #categorize-transactions}

Transactions that still need an envelope show an amber **Choose envelope** pill (Tiller sheets: **Choose category**). Tap it to pick an envelope from the Recent, Frequent, Expense, Income, or Transfer tabs. The change shows straight away and saves in the background.

When any transaction needs an envelope, a card at the top of the list shows how many. Tap **Review** to see only those transactions, or **✕** to hide the card.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-transaction-categorization.jpg" alt="Envelope picker for categorizing a transaction, organized into Recent, Frequent, Expense, Income, and Transfer tabs" caption="Assigning an envelope to a transaction" %}

---

## Search and Filter <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #search-and-filter}

Type in the search box to match a transaction's description, envelope, account, amount, date, or tags.

For more, tap **Advanced** at the right end of the search box (a **⌄** chevron on a phone). A filter card opens below it:

| Filter | What it does |
|---|---|
| **Envelope** (Tiller: **Category**) | Show only one envelope's transactions. |
| **Account** | Show only one account's transactions. |
| **Tag** | Show only transactions with a certain tag. |
| **Dates** | Show only transactions from one date to another. Leave either end empty to keep it open. |
| **Clear filters** | Remove every filter. The card also shows how many transactions match. |

While the filter card is open, the search box matches descriptions only. Use the filters for the rest.

**Filter chips.** Close the card and each filter you've set shows as a small chip above the list, for example **Groceries ✕** or **11/1/26 – 11/30/26 ✕**. Tap a chip to remove just that filter, or **Clear** to remove them all. The Transactions tab icon also gets a small red search badge, so you can tell from any tab that the list isn't showing everything.
{: .notice--info}

---

## Views <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>
{: #views}

Pick a view from the menu next to **＋**. The app opens on **Day** and remembers your choice on each device.

| View | What it shows |
|---|---|
| **Day** | Every day in one scrolling list, as described above. |
| **Week** | A week at a time, a tall column for each day with every transaction listed. Tap a day for its details. |
| **Month** | A calendar. Each date shows count circles for its transactions; tap a date to list them. |
| **Table** | A table with a column for each detail. |

On a phone, the list always works like **Day**, so it's easy to scroll.

---

## Sort Order <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>
{: #sort-order}

The list starts with the newest transactions at the top. Tap the **Sort** button to put the oldest at the top instead, and tap it again to switch back. Day and Table both follow it, and the app remembers your choice. Month and Week are always in date order, so the button is hidden there.

---

## Filter by Type <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>
{: #filter-by-type}

Tap the **Filter** button to choose what's in the list. The choices are in two groups:

- **Type:** **Expenses**, **Income** and **Transfers**. Tap one to hide or show it.
- **Timing:** **Expected** and **Late only**. This group is hidden if you've turned **Expected Transactions** off in [Settings](/ue26/companion-settings/#turn-features-on-or-off).

**Expected** charges are upcoming [recurring](/ue26/companion-recurring/) charges that haven't arrived yet. They're hidden to start. Turn them on to see what's coming, with a dashed envelope pill and an **Expected** label, or a red **Late** label once one is overdue.

The button shows what you've chosen:

- **Grey outline:** the usual list.
- **Orange ring:** expected charges are shown.
- **Filled in, with a number:** you've hidden one or more types. The number is how many.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-transactions-filter.jpg" alt="Transactions filter menu open: Expenses, Income and Transfers on under Type, Expected on and Late only off under Timing, and expected charges showing in the list" caption="The filter menu, with expected charges shown" %}

**Late only** lists every overdue charge at once, whatever date you're looking at. Tap the ↺ button in the panel to go back to the default.

You can match, skip or edit an expected charge right from the list. See [Match or Skip a Charge](/ue26/companion-recurring/#match-or-skip).

---

## Learn More

- [Recurring Transactions](/ue26/companion-recurring/): subscriptions, bills and paychecks, and what's coming next
- [Categorizing Transactions](/ue26/categorize-transactions/): suggested envelopes, confidence scores, and the full walkthrough
- [Split Transaction](/ue26/split-transaction/): split one transaction across several envelopes
- [Merchant Logos](/ue26/companion-settings/#merchant-logos): add logos for merchants the app doesn't recognize
