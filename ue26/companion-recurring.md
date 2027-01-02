---
layout: single
title: 'Recurring Transactions <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>'
description: "Find your subscriptions, bills and paychecks, tag them, and see what's coming next."
permalink: /ue26/companion-recurring/
toc: true
toc_label: "On This Page"
---

The app looks through your transactions for charges that repeat on a schedule: subscriptions, bills, paychecks, transfers and more. Confirm the ones that are real, and the app tags them, shows when the next one is due, and warns you when one is late.

Don't want this? You can turn all of it off, or just the tags or the expected charges. See [Turn Features On or Off](/ue26/companion-settings/#turn-features-on-or-off).
{: .notice--info}

---

## Open Recurring

- On the **Transactions** tab, tap the **Recurring** button (<i class="fas fa-repeat" aria-hidden="true"></i>) in the toolbar. A dot on it means there are new suggestions.
- On **Insights**, the **Upcoming Recurring** card links to it too.

Recurring opens on **My Recurring**, the items you've confirmed. When the app finds new ones, a banner at the top says how many. Tap **Review** to see them.

---

## Review Suggestions
{: #review-suggestions}

Each suggestion shows the merchant, how often it comes, its usual amount and when the next one is expected.

- **Likely** and **Possible** pills give the item's score from 0 to 100. Tap the pill to see why, for example how steady its timing and amount are and how many times it has come.
- Tap **Recurring** to confirm it, and pick one or more types: Subscription, Bill, Utility, Insurance, Loan, Membership, Income, Savings, Donation or Other. The app suggests a type to start with.
- Tap **Ignore** for things that aren't really recurring. They won't be suggested again.

Transfers are left out of suggestions unless you include them under **Filter**.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-recurring-suggestions.jpg" alt="Recurring Suggestions: Cinema with a Possible pill, and a score popup showing 85 out of 100 for timing, amount and history" caption="Suggestions, with a score explained" %}

Your choices are saved to a **Recurring Rules** tab in your Google Sheet, so they're the same on every device.
{: .notice--info}

---

## My Recurring
{: #my-recurring}

Your confirmed items, grouped by type, with a monthly total for each group. Use **Filter** to show only certain types, tags, frequencies, or **Active**, **Ended** or **Skipped** items, and sort the list. Tap a group's header to fold it.

An item is marked **Ended** when no charge has come for a while after the next one was due.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-recurring-mine.jpg" alt="My Recurring with confirmed items grouped by type, each group showing its monthly total" caption="My Recurring" %}

### Edit an Item
{: #edit-an-item}

Tap **Edit** on an item to open its panel:

| Field | What it does |
|---|---|
| **Status** | **Recurring** or **Ignore**. |
| **Tags** | The tags put on its transactions. See [Recurring Tags](#recurring-tags). |
| **Next date** | When the next charge is expected. The app works it out from your transactions; type a date to set it yourself, or **Use calculated** to go back. Changing how often the item comes (**Weekly**, **Monthly** and so on) changes this date too. |
| **Amount** | The amount of the next charge only, for when you know this one will be different. |
| **Match** and **Skip** | Match the next charge to a transaction, or skip it. See [Match or Skip a Charge](#match-or-skip). |
| **Note** | Anything you want to remember about it. |

Tap **Save** to keep your changes, or **Cancel** to drop them. **Delete rule** removes it.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-recurring-edit.jpg" alt="Mobile Wireless open for editing with Status, Tags, Next date, Amount, Match, Skip and Note, and Delete rule, Cancel and Save" caption="Editing a recurring item" %}

---

## From a Transaction
{: #from-a-transaction}

Open any transaction to see a **Recurring** row in its details:

- If it belongs to a recurring item, you'll see the item's name and how often it comes. Tap **View** to open it.
- If it doesn't, tap **Make recurring**. Pick its **Type** and, if the app hasn't seen it repeat yet, how often it comes. Then tap **Save**.

A charge that was matched to the wrong item can be taken out of it, and **Put back** later.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-recurring-make.jpg" alt="StreamFlix transaction details with Make recurring open: repeats monthly, Type Subscription, and Save" caption="Make recurring from a transaction" %}

---

## Recurring Tags
{: #recurring-tags}

Each confirmed item's transactions are tagged **Recurring**, plus its type (for example **Subscription**) and how often it comes (**Weekly** to **Annual**), so you can search or filter by these tags anywhere in the app or in your sheet.

**New charges are tagged automatically** when your transactions load, but only for items you've confirmed as **Recurring**, and only charges from that item's own merchant. Suggestions and ignored items are never tagged.

To stop the app from adding tags to your sheet, turn off **Automatic Tags** in **Settings** (under **Recurring Transactions**). Tags you already have stay.

If a bill shows up under a new name on your statement, the app still counts it so the item isn't shown as late, but it doesn't tag it. Tag it yourself, or use **Make recurring** on the transaction.

### Tagged, No Rule
{: #tagged-no-rule}

Charges with a **Recurring** tag that no confirmed item covers show in Suggestions as **Tagged, no rule**. That happens when the tag was added by hand or in your sheet, or when a charge no longer matches its item (for example, you moved it to a different envelope).

- Tap **Recurring** to make them an item.
- Tap **Remove tag** to take the Recurring, type and frequency tags off them together.

---

## Expected Charges
{: #expected-charges}

When a recurring item's next charge is due, it shows on the [Transactions tab](/ue26/companion-transactions/) before it arrives:

- In the list and on the calendar it has a dashed envelope pill, an outlined count circle, and an **Expected** label, or a red **Late** label once it's overdue.
- Expected charges are hidden to start. Turn them on with the filter button. See [Filter by Type](/ue26/companion-transactions/#filter-by-type).
- When the real transaction arrives, it replaces the expected one.
- Don't want to see them at all? Turn off **Expected Transactions** in [Settings](/ue26/companion-settings/#turn-features-on-or-off).

The **Upcoming Recurring** card on [Insights](/ue26/companion-home/) lists everything due in the next 30 days.

### Match or Skip a Charge <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>
{: #match-or-skip}

Sometimes a charge comes in under a different name or amount, or doesn't come at all. Swipe the expected charge in from its right edge (or tap the edge) to see three buttons:

| Button | What it does |
|---|---|
| **Match** | Pick the transaction that paid this charge. The closest ones by date and amount are listed first, or search all your transactions. It gets the item's tags and counts as its charge. |
| **Skip** | This charge won't happen, for example a month you paused a subscription. The app moves on to the next one. |
| **Edit** | Open the item to change its details. |

<div class="screenshot-grid">
{% include figure class="phone-screenshot" image_path="/assets/images/companion-transactions-expected-actions.jpg" alt="A late Mobile Wireless charge in the Transactions list with Match, Skip and Edit buttons showing on its right side" caption="Match, Skip and Edit on an expected charge" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-transactions-match.jpg" alt="Match a transaction window for a $60.00 Mobile Wireless charge, with a search box and a list of transactions, each with a Match button" caption="Pick the transaction that paid the charge" %}
</div>

**Changed your mind?**

- **Undo a match:** open the transaction and tap **Unmatch** in its Recurring row.
- **Undo a skip:** on **My Recurring**, set the **Filter** status to **Skipped**, then tap **Undo**.
