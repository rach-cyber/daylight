# Daylight planner

A daily life planner around a living koi pond, in one HTML file: tasks, reminders, calendar, habits, goals, progress dashboards, savings and net worth, stocks, meals and notes. Light and dark themes. No build step and no server.

## Put it online with GitHub Pages

1. Create a **public** repository, for example `daylight`, and add `index.html` and this README. (GitHub Pages needs a paid plan for private repositories.) The code holds none of your plans.
2. In the repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open `https://<username>.github.io/daylight/` after a minute or two.

## Turn on GitHub sync

1. Create a second, **private** repository, for example `planner-data`. The app refuses to sync to a public one.
2. Create a fine-grained personal access token limited to that repository, with **Contents: read and write**. Add **Issues: read** to see issues assigned to you there. Set an expiry date.
3. In the app, open **Sync**, enter `<username>/planner-data` and the token, and connect. Repeat on each device.

Plans are saved to `planner-data.json`. If two devices change the same entry, the newer edit wins.

## Keep the token safe

- It is stored in the browser's localStorage and sent only to `api.github.com`. Never commit it.
- All your GitHub Pages sites share one browser origin, so code on any of them could read it. Limit the token to the data repository, and revoke it if you lose a device.
- `planner-data.json` includes any balances and holdings you enter. Keep that repository private, and never enter account numbers.

## Reminders

Pop-ups, sound and browser notifications work while the page is open. For reminders with it closed, use **Settings & sync > Download reminders (.ics)** and import the file into your calendar.

## Stock prices and exchange rates

- Prices can be typed in, or fetched for US-listed shares with a free [Finnhub](https://finnhub.io) key (Stocks page, bottom). The key stays in your browser.
- **Get today's rates** on the wealth page uses the public Frankfurter API.
- Portfolio checks compare your holdings with limits you set. They are general information, not financial advice.

## Light and dark

Set the switch under the logo to **Auto** and the planner turns dark at 7 pm and light at 7 am, by the device's clock. Both times can be changed in **Settings & sync**.

## Google Calendar

Live Google Calendar sync uses Claude's own connection, so it works only in the copy of this planner inside Claude. On this site, use **Download reminders (.ics)** instead.
