# UAE Remote Jobs Daily

A living dataset of remote and UAE-workable job postings in IT operations, GRC/compliance, cloud, and AI automation, collected every day by my [job-scan-automation](https://github.com/aminafara123/job-scan-automation) pipeline.

Each morning (at a randomized time between 08:00 and 12:00 UAE) the pipeline publishes its latest scan here automatically: roughly 4,500 postings pulled from ten public sources and feeds, filtered to relevant lanes, location-triaged, and deduplicated against everything already seen. **Commits in this repository are made by that automation**, via `publish_daily.py`, which is the whole point: this repo is the pipeline's public heartbeat.

## Use it

- **What you get:** one RSS item a day with that day's count of relevant and new postings and a link to the full report. Email delivery is on the way.
- **RSS feed:** https://aminafara123.github.io/uae-remote-jobs-daily/feed.xml
- **Email:** [subscribe here](BUTTONDOWN_FORM_URL) <!-- PLACEHOLDER: replace BUTTONDOWN_FORM_URL after creating the Buttondown account -->

Reports go back to 2026-09-16. The publish runs unattended on a scheduled task. A few days were missed when my PC slept through the publish window, and I backfilled most of them by hand.

<!-- CHECKED -->Last automated check: 2026-12-19 11:31 UAE<!-- /CHECKED -->

## Why this exists

Job boards show you a moment. A dataset shows you the market. Thirty days of daily reports reveal which postings are fresh, which linger, how fast the good ones close, and how thin the genuinely UAE-eligible remote market really is once you strip the postings that say "Remote" but mean "Remote (US only)".

## Reading a report

Each daily file lists the postings that passed three gates that day: lane keywords (GRC/compliance, IT administration, cloud, AI automation), an exclusion list (off-lane roles, nationality-restricted postings, known ghost-posting patterns), and location triage, where every posting is tagged eligible, verify, or unknown, because location claims on job boards are claims, not facts.

## Recent scans

<!-- INDEX -->
| Date | Relevant postings | New that day | Link |
|---|---|---|---|
| 2026-12-19 | 217 | 7 | [report](reports/2026-12-19.md) |
| 2026-12-17 | 219 | 4 | [report](reports/2026-12-17.md) |
| 2026-12-15 | 228 | 16 | [report](reports/2026-12-15.md) |
| 2026-12-14 | 234 | 7 | [report](reports/2026-12-14.md) |
| 2026-12-13 | 234 | 1 | [report](reports/2026-12-13.md) |
| 2026-12-12 | 241 | 10 | [report](reports/2026-12-12.md) |
| 2026-12-11 | 234 | 6 | [report](reports/2026-12-11.md) |
| 2026-12-10 | 234 | 8 | [report](reports/2026-12-10.md) |
| 2026-12-08 | 236 | 15 | [report](reports/2026-12-08.md) |
| 2026-12-07 | 223 | 6 | [report](reports/2026-12-07.md) |
| 2026-12-06 | 219 | 3 | [report](reports/2026-12-06.md) |
| 2026-12-05 | 215 | 10 | [report](reports/2026-12-05.md) |
| 2026-12-04 | 225 | 17 | [report](reports/2026-12-04.md) |
| 2026-12-03 | 222 | 10 | [report](reports/2026-12-03.md) |
| 2026-12-02 | 215 | 7 | [report](reports/2026-12-02.md) |
| 2026-12-01 | 221 | 13 | [report](reports/2026-12-01.md) |
| 2026-11-30 | 217 | 4 | [report](reports/2026-11-30.md) |
| 2026-11-28 | 213 | 4 | [report](reports/2026-11-28.md) |
| 2026-11-27 | 229 | 7 | [report](reports/2026-11-27.md) |
| 2026-11-25 | 219 | 17 | [report](reports/2026-11-25.md) |
| 2026-11-24 | 216 | 12 | [report](reports/2026-11-24.md) |
| 2026-11-23 | 217 | 7 | [report](reports/2026-11-23.md) |
| 2026-11-21 | 217 | 4 | [report](reports/2026-11-21.md) |
| 2026-11-20 | 230 | 13 | [report](reports/2026-11-20.md) |
| 2026-11-18 | 208 | 5 | [report](reports/2026-11-18.md) |
| 2026-11-16 | 203 | 8 | [report](reports/2026-11-16.md) |
| 2026-11-15 | 209 | 5 | [report](reports/2026-11-15.md) |
| 2026-11-14 | 204 | 5 | [report](reports/2026-11-14.md) |
| 2026-11-13 | 207 | 6 | [report](reports/2026-11-13.md) |
| 2026-11-11 | 213 | 7 | [report](reports/2026-11-11.md) |
<!-- /INDEX -->

## About

Built and operated by Al Amin Bashir Afara, Dubai: [github.com/aminafara123](https://github.com/aminafara123) · [linkedin.com/in/aminafara](https://www.linkedin.com/in/aminafara). Post data comes from public APIs and feeds accessed politely (honest User-Agent, rate limits, no login automation). Listings belong to their respective posters.
