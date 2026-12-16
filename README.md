# The Bakery Shop: Dashboards

![The Bakery Shop logo](logo.png)

Two mobile-first dashboards for The Bakery Shop, each a single static page hosted on GitHub Pages. Both use the bakery logo and the same brown, gold and cream palette with teal as the complementary color.

| Dashboard | File | Live page |
|---|---|---|
| Sales | `index.html` | https://sagi1237.github.io/claude-code-dashboard/ |
| HR Onboarding | `hr.html` | https://sagi1237.github.io/claude-code-dashboard/hr.html |
| Financial statement audit (Hebrew) | `audit.html` | https://sagi1237.github.io/claude-code-dashboard/audit.html |

The HR dashboard is described in [spec.md](spec.md). Working rules for this repo are in [practice.md](practice.md).

## HR Onboarding Dashboard

Tracks every new hire from signed offer to a confident first month.

- **Team filter:** All, Kitchen, Counter, Delivery, Admin.
- **KPI cards:** new hires this month, in progress, overdue tasks, average days to complete.
- **Onboarding pipeline:** one card per hire with a progress bar, a status badge (On track, Needs attention, Starting soon) and large Open Checklist and Send Reminder buttons.
- **Next tasks:** tap a task to mark it done; progress and counts update straight away.
- **Starting soon:** hires starting within 14 days.
- **Onboarding by stage:** how many hires are at each stage.
- **Mobile friendly:** single column on phones, bottom tab bar, every button at least 56 px.

- **Add New Hire:** the "+" button opens a form (name, role, team, start date).
- **Candidates:** job applicants with position, team, date applied, optional Call and Email buttons, and a stage you can change (New, Phone Screen, Interview, Trial Shift, Offer, Hired, Rejected). "Add Candidate" adds one. Setting "Hired" does not create a new hire; add them with "+".
- **Weekly hours and staffing**: for Sunday to Friday of the coming week, management enters opening and closing times or marks the day closed, and sets each department's staffing as a percentage of a regular day (100%). The matching number of employees is shown, rounded up. In live mode it is saved to Airtable; holidays listed in the `Holiday Calendar` table appear next to the date.
- **Calendar**: a month view built from the `Weekly Hours` and `Holiday Calendar` tables and new hires' start dates. Closed and busy days are colored and marked; tap a day for its hours, staffing, notes and who starts. Hours entered by management override the holiday calendar. Connected mode reloads every 5 minutes and with **Refresh**; demo mode shows sample start dates and Saturdays until holidays are loaded.
- **Update holidays:** a button under the calendar gets Israeli holidays from [Hebcal](https://www.hebcal.com) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) for about a year ahead and marks each as Closed, Busy or Open by the bakery's rules. In live mode it adds only the missing ones to the `Holiday Calendar` table (`Name`, `Date`, `Day Type`, `Holiday`), so manual changes are kept; a deleted row comes back. In demo mode they are shown and not saved.
- **English and Hebrew:** a button in the header switches the HR dashboard between English (left to right) and Hebrew (right to left); the choice is remembered on that device. Names, notes and other text you typed are shown as stored. The sales dashboard is English only.
- **Two modes:**
  - *Demo* (default): mock data. Changes are lost on reload.
  - *Live*: tap **Connect to Airtable**. The dashboard shows your base, and saves new hires, ticked tasks and candidates to it.

Send Reminder only shows a message in this prototype. "Avg Days to Complete" is a mock figure in demo mode and blank in live mode. Adding a hire has been tested against a real base; ticking tasks and the candidates section have been tested against a stand-in database only.

### Connect to Airtable

You need an Airtable base with the tables `New Hires`, `Checklist Template` and `Onboarding Tasks`, and an automation that creates the checklist tasks for each new hire. The automation must be switched on. The Candidates section also needs a `Candidates` table with the fields `Name`, `Position`, `Team`, `Stage`, `Applied Date`, `Phone` and `Email`. Weekly hours need a `Weekly Hours` table (`Date`, `Open Time`, `Close Time`, `Closed`, `Notes`, `Kitchen %`, `Counter %`, `Delivery %`, `Admin %`) and a `Departments` table (`Team`, `Regular Staff`).

1. [Create a personal access token](https://airtable.com/create/tokens) with the scopes `data.records:read` and `data.records:write`, limited to the HR onboarding base only.
2. Open the dashboard, tap **Connect to Airtable**, and enter the base ID (or the base's link) and the token.

The token is kept only in that browser tab and is sent only to Airtable (the page also calls Hebcal for holidays, without the token). It is gone when you close the tab or tap **Disconnect**. Anyone with the token can read and change the base, so use it only on your own device, and never put it in the code or this repository.

## Sales Dashboard

A sales overview with these features:

- **Date range buttons:** Today, 7 Days, 30 Days, 90 Days.
- **KPI cards:** total sales, orders, average order and items sold, each with a % change vs the previous period.
- **Sales over time:** touch or hover the chart to see the value at any point.
- **Top sellers:** ranked top 5 products by units sold.
- **Sales by category:** donut chart with a large legend (Breads, Pastries, Cakes, Drinks).
- **Busiest hours:** bar chart with the peak hour highlighted.
- **Low stock alert:** items about to sell out today.
- **Recent sales:** the latest orders.
- **Add Sale:** large floating button that opens a sheet to record a sale (kept in memory, so it resets on reload).
- **Mobile friendly:** single column on phones, bottom tab bar, every button at least 56 px.
- **Branding:** the bakery logo and a palette taken from it, with teal as the complementary color.

All figures come from generated sample data, not a real sales system.

## Run locally

Open `index.html` (sales) or `hr.html` (HR) in a browser, or serve the folder:

```bash
npx http-server -p 8080 .
```

## Host on GitHub Pages

Push the repository, then in **Settings → Pages** choose the `main` branch and the `/ (root)` folder.

## Financial Statement Audit Screen (`audit.html`)

A Hebrew, right-to-left screen for auditing a client's books alongside the Conto accounting program. It reads the uniform-structure file (מבנה אחיד, `BKMVDATA.TXT`) that Conto imports. The file is read in the browser only and is never uploaded; reloading the page clears everything.

- **Loading:** choose `BKMVDATA.TXT`, or tap "נתוני דוגמה" for a fictitious company with deliberate errors. Hebrew encoding (old DOS CP862, Windows-1255, ISO-8859-8) and reversed letter order are detected automatically and can be set by hand.
- **Checks:** record lengths (B100 = 317, B110 = 376), total debit equals credit, unbalanced entries, account totals (B110) against the sum of movements (B100), accounts missing from the account list or without a trial balance code, opening balances, dates outside the tax year, possible duplicates, Saturday entries, entries posted after year end, large round amounts, gaps in entry numbers, and large amounts without details or reference.
- **Trial balance:** grouped by trial balance code, with closing balance from movements, the B110 balance (differences in red), extra entries and the adjusted balance.
- **Ledger:** tap an account in the trial balance or findings to see its movements and running balance.
- **Extra entries (פקודות נוספות):** draft balanced adjustment entries; they show in the adjusted trial balance. Conto cannot import them, so they are typed into Conto by hand (עריכה ← פקודה נוספת חדשה).
- **Export:** findings, trial balance and extra entries to CSV (opens in Excel).

Tested with the demo data and with a generated DOS-encoded, reversed-order file. Not yet tested against a real client file.

