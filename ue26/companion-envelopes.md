---
layout: single
title: "Envelopes Tab"
description: "Envelope balances, envelope details and insights, budgets and templates, and envelope settings."
permalink: /ue26/companion-envelopes/
toc: true
toc_label: "On This Page"
---

See all your envelopes and their current balances at a glance, then tap into any envelope for charts and recent transactions.

---

## Envelope Balances
{: #envelope-balances}

Envelopes are organized in collapsible groups, just like the sheet. Tap an envelope to open its details.

- **Group rows** show how many envelopes are in the group and its total. A red count means that many are overdrawn.
- **Sort:** tap the **Sort** button in [the tools row](#the-tools-panel) to order by name or balance. The groups are sorted the same way.
- **% spent:** under each progress bar, how much of the envelope's money (its starting balance plus what was funded this month) has been spent.
- **Open a progress bar:** tap it to see Funded, Spent, and Remaining. Each envelope remembers whether you left it open or closed.

If your sheet has an **Emoji** column, each envelope's emoji shows in place of the envelope icon. Savings envelopes show the money bag and the emoji.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-balances.jpg" alt="Envelope balances view showing a list of envelopes with color-coded progress bars" caption="Envelope balances with color-coded progress bars and funded/spent/remaining detail" %}

**Looking at a different month?** Tap the month and year at the top of the screen.

---

## Add an Envelope
{: #add-an-envelope}

1. On the **Envelopes** tab, tap **Envelopes** in the tab bar again. A row of round buttons appears above the list (see [The Tools Row](#the-tools-panel)).
2. Tap **＋**.
3. Fill in the **Name**, pick a **Group** (or type a new one), and choose the **Type**: **Expense**, **Income** or **Transfer**. You can also [choose an emoji](#choose-an-emoji).
4. Tap **Create Envelope**. It's added to your sheet and appears in the list.

To set its funding account, savings target or switches, open it and tap the pencil (see [Edit an Envelope](#edit-an-envelope)).

---

## Envelope Details
{: #envelope-details}

Tap an envelope to open its details. Each section opens and closes with a tap, and the app remembers which ones you left open.

| Section | What's in it |
|---|---|
| **Envelope Insights** | Charts for the envelope, starting with the Summary card. See [below](#envelope-insights). |
| **Recent Activity** | Two tabs: **Spending**, the transactions in this envelope, and **Funding**, the money put into it. Each tab shows its count. |
| **Budget & Templates** | Change the envelope's monthly budget and funding template amounts. Only on sheets using [Budget Tools](/ue26/budget-tools/). See [below](#budget--templates). |
| **Additional Details** | The envelope's setup: Funding Account, Group, Type, Savings Target, and tags for **Favorite**, **Sweep**, and **Hidden from funding**. |

<div class="screenshot-grid">
{% include figure class="phone-screenshot" image_path="/assets/images/companion-recent-activity.png" alt="Groceries envelope details with Recent Activity open on the Spending tab, showing transactions grouped by month" caption="Recent Activity: Spending and Funding tabs" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-additional-details.png" alt="Additional Details showing the Setup card: Funding Account Everyday Checking, Group Food, Type Expense, and a Favorite tag" caption="Additional Details: the envelope's setup" %}
</div>

### Edit an Envelope

Tap the **pencil** next to the envelope's name to edit it: name, emoji, group, type, funding account, savings target, and the Favorite and Sweep switches. Changes show everywhere straight away.

### Hide an Envelope <i class="fas fa-eye" aria-hidden="true"></i>
{: #hide-an-envelope}

While you're editing, the pencil is replaced by an **eye**. Tap it to hide the envelope from funding, or show it again. Hidden envelopes drop out of the list right away (unless you're viewing **Hidden** or **All**).

If the envelope still has money in it, or is overdrawn, the app asks first, so that money isn't forgotten. A red **!** on a group means one of its hidden envelopes doesn't have a $0 balance. Tap it to see which.

### Choose an Emoji
{: #choose-an-emoji}

The **Emoji** box sits to the left of the envelope's name, in both Edit Envelope and New Envelope.

1. Tap the **Emoji** box. An emoji picker opens (from the bottom of the screen on a phone).
2. Browse by category, or type in **Search**, for example "phone" or "car".
3. Tap an emoji. It replaces the one in the box and the picker closes.
4. Tap **Update** to save.

To go back to the regular envelope icon, open the picker and tap **Remove**. **Done** closes it without changing anything.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-emoji-picker.png" alt="Edit Envelope for Groceries with the emoji picker open at the bottom: Remove, Choose an emoji, Done, category icons, a Search box, Frequently used and Smileys and People emojis" caption="The emoji picker while editing an envelope" %}

---

## Envelope Insights <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #envelope-insights}

Open any envelope for a full set of insights. The first card, **Summary**, shows the numbers at a glance:

- **Balances:** Current and Total balance.
- **Spending:** This month and last month.
- **Budget / Funding:** the envelope's Budget and how much is Funded, with a **Budget used** bar. The bar is green, turns amber near your budget, and red once you're over.

After that come the charts: current balance, a 12-month spending history chart, spending comparisons, funding and spending, and a savings plan toward the envelope's target. Tap a bar or point on any chart to focus on that period.

**Funding & Spending** has two rings. The outer ring is how much of the budget is funded. The inner ring is how much of the envelope's money (its starting balance plus what was funded) has been spent. Tap a ring, or a line below it, to see its amount.

<div class="screenshot-grid">
{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-insights-summary.png" alt="Groceries envelope's Summary card: Balances current and total $444.63, Spending this month -$142.87 and last month -$513.28, Budget $600 and Funded $300, Budget used 24%" caption="Summary" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-insights-balance.jpg" alt="Current Balance chart for the Groceries envelope" caption="Balance" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-insights-spending-history.jpg" alt="Spending History chart for the Groceries envelope showing monthly totals and a trend vs. the prior month" caption="Spending History" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-insights-spending-comparison.jpg" alt="Spending Comparison chart for the Groceries envelope" caption="Spending Comparison" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-insights-funding-progress.jpg" alt="Funding and Spending rings for the Groceries envelope: funded $300.00 (50%), spent $142.87 (24%), current balance $444.63, left to fund $300.00" caption="Funding & Spending" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-insights-savings-balance.jpg" alt="Savings Plan chart for the Car Maintenance envelope, 39% of the way to its target" caption="Savings Plan" %}
</div>

You choose which charts appear, and in what order, in [Envelope Settings](#envelope-settings).

---

## Budget & Templates
{: #budget--templates}

Change an envelope's budget and funding template amounts from a given month, without opening the sheet. This section appears only when your sheet uses [Budget Tools](/ue26/budget-tools/). It works the same way as **Payday → Budgets** and **Funding Templates** in the sheet's add-on, and both save to the same place.

Open the envelope, expand **Budget & Templates**, and pick a tab.

**Budget**
1. Pick the **Budget Month** with the **‹ ›** arrows or the month box. The **Current month** tag shows when you're on the sheet's budget month.
2. The budget in effect for that month is shown in large type. If it changes later, you'll see when, for example *Changes to $600.00 in Dec*.
3. Enter a **New Amount** and tap **Save Budget**.

**Funding Templates**
1. Pick the **Funding Month**.
2. Change any template's amount, or tap **×** to remove a template from that month on.
3. Tap **+ Add Template** and choose a template from the list, or choose **➕ New template…** and type a name.
4. Tap **Save Funding**.

<div class="screenshot-grid">
{% include figure class="phone-screenshot" image_path="/assets/images/companion-budget-templates-budget.png" alt="Budget and Templates on the Budget tab: Budget Month December 2026 marked Current month, budget $600.00, a New Amount box and Save Budget" caption="Budget tab" %}
{% include figure class="phone-screenshot" image_path="/assets/images/companion-budget-templates-funding.png" alt="Budget and Templates on the Funding Templates tab: Funding Month December 2026, Paycheck 1 and Paycheck 2 at $300.00, Add Template and Save Funding" caption="Funding Templates tab" %}
</div>

Changes apply from the month you pick onward. Earlier months keep their amounts. Save buttons stay greyed out until you've changed something.
{: .notice--info}

---

## Envelope Settings <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #envelope-settings}

### The Tools Row <span class="badge-updated"><i class="fas fa-pen" aria-hidden="true"></i> Updated in 27</span>
{: #the-tools-panel}

Tap **Envelopes** in the tab bar again (the small arrow next to the name is the hint) to show a row of round buttons above the list. Tap it once more to hide them; the app remembers whether you left them open.

| Button | What it does |
|---|---|
| **＋** | Create a new envelope. |
| **Filter** | Show Visible, Favorite, Overspent, Positive, Zero, Income, Transfer, All, or Hidden envelopes. Group totals add up only the envelopes you're showing. |
| **Group** | Group envelopes by Account, Group, Type, Visibility, or Off. |
| **Sort** | Order by name (A–Z or Z–A) or by balance (high to low or low to high). |
| **Settings** | Open Envelope Settings. |

**Filter**, **Group** and **Sort** each open a small panel of pills. The button is filled in while a filter is on.

{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-tools.jpg" alt="Envelopes tools row with the plus, Filter, Group, Sort and Settings buttons, and the Filter panel open showing Visible, Favorite, Overspent, Positive, Zero, Income, Transfer, All and Hidden pills" caption="The tools row with the Filter panel open" %}

### Rearrange Groups <span class="badge-new"><i class="fas fa-star" aria-hidden="true"></i> New in 27</span>
{: #rearrange-groups}

Tap **Rearrange** at the bottom left of the list, then drag the groups into the order you want, and tap **Done**. The order is saved separately for each **Group** choice.

### The Settings Panel

Tap **Settings** in the tools row. Settings are grouped in sections, with switches to turn things on and off.

| Setting | What it does |
|---|---|
| **Column Visibility** *(computer only)* | Choose columns: Spent, Budget, Funded, Remaining, Total Balance, Beginning Balance, Previous Spend, Transaction Count. Phones show envelopes as cards, so this section only appears on larger screens. |
| **Progress Bar** | Show or hide each envelope's progress bar, and **Show expanded by default** to open every bar with its Funded, Spent, and Remaining. Envelopes you open or close yourself keep your choice. |
| **Envelope Insight Charts** | Choose which cards appear when you open an envelope: Summary, Current Balance, Funding & Spending, Spending Comparison, Spending History, Savings Plan. |

{% include figure class="phone-screenshot" image_path="/assets/images/companion-envelope-settings.png" alt="Envelope Settings panel with Progress Bar and Envelope Insight Charts numbered 1 to 6 starting with Summary" caption="Envelope Settings. The numbers show the order charts will appear" %}

**Tip:** for columns and charts, the order you check them is the order they appear. The number next to each chart shows its position.
{: .notice--info}

Column choices are remembered by the browser you set them in. If you use the app on both your phone and computer, set them on each.
{: .notice}
