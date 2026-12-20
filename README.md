# Tally Insights for Windows

Dashboards from your Tally data (sales, purchases, expenses), alerts on expenses that are rising and where to control them, which clients to focus on, and automatic payment reminders to clients by email / WhatsApp.

**New in this version:** ask questions about your business in plain words (with charts, using your own free Gemini key), every voucher and ledger from Tally, due lists as PDF / Word / JPEG, Excel download of any table, slow & dead stock, customer & item trends, a daily or weekly summary email, a list of old clients to win back, expenses this year vs last year with monthly budgets, cost per unit made, and earlier financial years kept for comparison.

## ⬇️ Download

**[Download TallyInsights-windows.zip (latest version)](https://github.com/ashish1aryan/tally-insights/raw/main/downloads/TallyInsights-windows.zip)**

All versions: [Releases](https://github.com/ashish1aryan/tally-insights/releases)

## Install

1. Download the zip above.
2. Right-click the zip → **Properties** → tick **Unblock** (if shown) → **OK**.
3. Right-click → **Extract All**, to a permanent folder such as `C:\TallyInsights`.
4. Open the folder and double-click **TallyInsights.exe**. Tip: right-click it → *Send to* → *Desktop (create shortcut)*.
5. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway** (the app is not code-signed).

It opens with demo data. To use your own data:

1. In Tally: **F1 Help › Settings › Connectivity** → *TallyPrime acts as* **Both**, port **9000**. Restart Tally and open the company (or companies) you want to read.
2. In Tally Insights: open the **company switcher** (top left) → **＋ Add company from Tally…** → **List companies open in Tally** → choose a company → **Add & read this company**. Repeat for each company you want; you choose which ones.
   If Tally runs on another PC in the office, enter that PC's name or IP address instead of `localhost` (Windows Firewall on that PC must allow port 9000).

Each company is kept separately (figures, client contacts, reminder settings and history), and you switch between them in the switcher. New companies start with automatic reminders **off**.
3. For reminders, set up email under **Settings › Email**. For Gmail, use an *App password*.

**If several people in the office use it:** turn on *automatic reminders* on **one PC only**. Each PC keeps its own reminder history, so two PCs sending would remind clients twice.

## Updating

Download the latest zip, close the app, and replace the program folder. Your data and settings are kept separately (in `%APPDATA%\TallyInsights`) and stay as they are.

**If figures look wrong:** Settings › *Check data against Tally* compares the app with Tally ledger by ledger; use *Copy report* to send the result for help.

Requires Windows 10 or 11 (uses Microsoft Edge to show the app window).
