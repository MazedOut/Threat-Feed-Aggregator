# Threat Feed Aggregator

**Collects known malicious IPs, links, domains and file hashes from public feeds into one Google Sheet.** Built with Google Apps Script, so there is no server to run.

![Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?logo=google&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)

[Demo sheet](https://docs.google.com/spreadsheets/d/1ssMykPh4QeCql5x0AVSh-YVxGu8N9H6HBLY14Wci1eA/edit?usp=sharing) · [Run it as a web app](https://script.google.com/macros/s/AKfycbwNMiytuI9L74XwJ3Ic_3AtDyQO3EbnaQ3eVG0gYIhJ6Tg-kWYYNn_BDq9JEeQWRaBP/exec) (may take a while, then check the sheet)

## What it does

1. Downloads the latest data from [URLhaus](https://urlhaus.abuse.ch/), [Feodo Tracker](https://feodotracker.abuse.ch/) and [PhishTank](https://phishtank.org/).
2. Picks out URLs, domains, IP addresses, and MD5 and SHA-256 hashes.
3. Skips anything already in the sheet.
4. Adds the new ones with their type, source and the time they were found.

| indicator | type | source | first_seen | notes |
| :--- | :--- | :--- | :--- | :--- |
| `203.0.113.7` | ip | FeodoTracker | 2026-01-01T06:00:00Z | |

## Set it up

1. Create a Google Sheet and open **Extensions → Apps Script**.
2. Paste in the contents of [`Code.gs`](Code.gs) and save.
3. Run `fetchAndStoreFeeds` once and allow the permissions. It creates the `iocs` tab for you.
4. To update daily, open **Triggers** and add a time-driven trigger for `fetchAndStoreFeeds`.

**Optional web app:** choose **Deploy → New deployment → Web app** to get a link that runs the update. If you allow access to "Anyone", anyone with the link can start a run on your account.

## Limits

- Indicators are found with text patterns, so some false matches get in. For example, `a.exe` in a link can be stored as a domain, and a feed's own website can appear in the list.
- If a feed is down or limits requests, that run skips it and notes it in the log.
- Old indicators are never removed, so check how recent one is before blocking it.

## Author

[Yash Jadhav](https://github.com/MazedOut)
