---
layout: single
title: "Payday Tab"
description: "Fund your envelopes when you get paid, and manage funding templates."
permalink: /ue26/companion-payday/
toc: true
toc_label: "On This Page"
---

When you get paid, use the Payday tab to give every dollar a job. Enter how much goes into each envelope, then fund them all at once.

Payday funding is available when the app is connected to a UE Sheet. It doesn't apply to Tiller Foundation sheets (see [Companion for Tiller](/ue26/tiller/)).
{: .notice}

---

## The Payday Screen <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #the-payday-screen}

At the top, three numbers keep you on track:

- **Available to Fund:** money you have that isn't in an envelope yet. It comes from your sheet: your [starting balance](/ue26/starting-balance/), plus income, less what you've already funded. Shows $0.00? Check that your paychecks are categorized with an **Income** envelope (see [How Transactions Affect Your Envelopes](/ue26/sheet-reference/#how-transactions-affect-your-envelopes)).
- **Remaining to Fund:** how much your envelopes still need, after taking off any extra in envelopes that are over-funded. It counts down to $0.00 as you enter amounts, and turns red if your envelopes have more than their budgets overall.
- **Total Funded:** the total of the amounts you've entered.

A status pill next to them tells you when everything is covered.

The **Payday** tab's icon helps too: a green **$** means there's money ready to fund, and a red **!** means you've funded more than you have.

Below them is the [Payday bar](#the-payday-bar), with the funding date and the Payday tools.

Envelopes are grouped by their funding account. Tap an account to open it, or use **+** / **−** to open or close them all. Each account's header shows how much its envelopes still need, or **$X over-funded** in red, with a red edge, when they have more than they need.

When you change the month, Payday shows **Loading Payday data…** until that month's numbers are in.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-payday-overview.jpg" alt="Payday tab showing Available to Fund, Remaining to Fund and Total Funded, the funding date and buttons, the Fill from a Template menu open, and envelopes below" caption="The Payday tab" %}

---

## The Payday Bar <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>
{: #the-payday-bar}

One slim bar holds the **Funding Date** and four round buttons. On a phone the buttons show just their icons.

| Button | What it does |
|---|---|
| **Fill from** | Shows your funding templates as pills. Tap one to fill in its amounts. |
| **Show** | Choose which envelopes are listed: **All**, **With an amount**, **Favorites**, **Underfunded** or **Negative balance**. Each shows how many envelopes it has. |
| **Edit** | Change your funding templates and budgets. See [Edit a Template](#edit-a-template) and [Edit Budgets](#edit-budgets). |
| **Sweep** | **All eligible** fills in amounts that bring every sweep-enabled envelope back to $0.00. See [Sweeping Envelopes](#sweeping-envelopes). |

---

## Fund Your Envelopes

1. Enter amounts for the envelopes you want to fund (see [Each Envelope](#each-envelope)), or tap **Fill from** to fill them from a [funding template](#funding-templates).
2. Check the **Funding Date** on the Payday bar. It defaults to today (or the 1st, if you're viewing a future month).
3. Tap **Fund Envelopes** at the bottom of the screen. It shows **Saving…**, then **Saved**.

The amounts are saved to your sheet's **Funding Transactions**, and your envelope balances update.

---

## Each Envelope <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #each-envelope}

{% include figure class="phone-screenshot" image_path="/assets/images/companion-payday-envelope.jpg" alt="Clothing envelope on the Payday tab: $75.00 to fund, a plus-minus button and funding amount box, progress bar, Balance, Budget, Funded and Remaining, and a notes box" caption="An envelope on the Payday tab" %}

- **Funding amount:** type how much to add.
  - Use **±**, inside the same box, to make it negative and take money *out* of the envelope.
  - You can type simple math, like `250+75`, and it's worked out for you.
- **Under the name:** how much the envelope still needs, **Fully Funded** when it's exactly covered, or **Overfunded $X** in red when it has more than its budget.
- **Progress bar and numbers:** the envelope's **Balance**, **Budget**, **Funded** so far this month, and **Remaining** to fund. Tap the progress bar to see these numbers.
- **Notes:** add a comment. It's saved with the funding in your sheet's Funding Transactions.

### Sweeping Envelopes

Sweeping empties an envelope's leftover balance (or covers its overspending) so it starts fresh. It works on envelopes that have **Sweep** turned on.

- **One envelope:** tap the broom icon next to its name.
- **All of them:** tap **Sweep** on the Payday bar, then **All eligible**.

A note like *"Swept $-25.00 on …"* is added automatically. Tap the broom again to undo before you fund.

---

## Funding Templates <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #funding-templates}

Templates save the amounts you usually give each envelope, for example one per paycheck. Tap **Fill from** on the Payday bar and pick one to fill in its amounts, then adjust anything before you fund.

Using [Budget Tools](/ue26/budget-tools/) in your sheet? Then the app isn't limited to the sheet's four templates:

- **Fill from** shows your four sheet templates first, then every other template.
- Template amounts can change from month to month. The amounts filled in are the ones for the month of your **Funding Date**.

### Edit a Template <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #edit-a-template}

1. Tap **Edit** on the Payday bar, then the **Funding Templates** tab.
2. Choose the template to edit (for example, **Paycheck 1**, **Paycheck 2**). If you have more than fit on the screen, swipe the list.
3. Change the amounts. Each account header shows how many envelopes have an amount and the total.
4. Tap **Save Template**. To leave without saving, tap **×**.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-payday-edit-templates.jpg" alt="Edit on Payday with the Funding Templates tab open: Paycheck 1 chosen among the template pills, Rename and Delete, and the Everyday Checking envelope amounts below" caption="Editing a funding template" %}

Editing a template only changes its saved amounts. Nothing is funded until you use the template on the Payday screen and tap **Fund Envelopes**.
{: .notice--info}

On a sheet using [Budget Tools](/ue26/budget-tools/), template changes start from the sheet's budget month. Earlier months keep their amounts. To change a template from a different month, use **Budget & Templates** in an [envelope's details](/ue26/companion-envelopes/#budget--templates).

### Edit Budgets <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>
{: #edit-budgets}

*Available on sheets using [Budget Tools](/ue26/budget-tools/).*

Change every envelope's budget at once, from a month you choose.

1. Tap **Edit** on the Payday bar, then the **Budgets** tab.
2. Pick the **Budget Month** the new budgets start from, with the **‹ ›** arrows.
3. Change the budgets you want.
4. Tap **Save Budgets**. Earlier months keep their budgets.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-payday-budgets.jpg" alt="Edit on Payday with the Budgets tab open: Budget Month December 2026 marked Current month, and each envelope's budget in a box, with Save Budgets at the bottom" caption="Changing budgets from a month forward" %}

To change one envelope's budget, you can also use **Budget & Templates** in its [details](/ue26/companion-envelopes/#budget--templates).

### Add a Template <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #add-a-template}

*Available on sheets using [Budget Tools](/ue26/budget-tools/).*

1. Tap **Edit** on the Payday bar, then the **Funding Templates** tab. Tap the round **+** button at the start of the template list.
2. Type a name and tap **Add** (or press Enter). **Cancel** brings the template list back.
3. Enter amounts for the envelopes that should get money from it.
4. Tap **Save Template**. The new template now appears in the **Funding Templates** list.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-payday-new-template.png" alt="Edit Templates with the new template name box showing Bonus, and Add and Cancel buttons" caption="Adding a template in Edit Templates" %}

A new template is only kept once it has at least one amount saved.

### Retire or Delete a Template <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #retire-or-delete-a-template}

*Available on sheets using [Budget Tools](/ue26/budget-tools/), for templates other than the sheet's four.*

- **Retire:** set every amount to $0.00 and tap **Save Template**. The template disappears from the Payday list but its history is kept. In the template editor it moves to the end of the list, faded. Enter amounts again to bring it back.
- **Delete:** once a template's amounts are all saved at $0.00, its **🗑 Delete** button turns on. Tap it, then **Delete** to confirm. The template and its history are removed for good.

The sheet's four templates can't be deleted from the app. To stop using one, pick a different template for that column in the sheet. See [Budget Tools](/ue26/budget-tools/#choose-which-four-templates-the-sheet-shows).
{: .notice}
