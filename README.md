![Subham under a warm golden moon with a violet sky and animated shooting stars](./profile-banner.svg)

# Hi, I’m Subham

I’m a B.Tech CSE & AI student. I build Telegram bots, make exam papers easier for students to find, and use SQL and Python to analyze how people use a product.

<p align="center">
  <a href="#see-it-in-action">Demos</a> &nbsp;·&nbsp;
  <a href="#ssctu-papers">SSCTU Papers</a> &nbsp;·&nbsp;
  <a href="#telegram-bot-lab">Bot Lab</a> &nbsp;·&nbsp;
  <a href="#data-analysis">Data Analysis</a> &nbsp;·&nbsp;
  <a href="#contribution-snake">Contribution Snake</a> &nbsp;·&nbsp;
  <a href="#find-me">Find me</a>
</p>

## See it in action

### SSCTU Papers

The Semester 1 archive shows the Internal 3 Engineering Mathematics paper alongside the semester, subject, year, and exam filters. [Open this filtered view](https://ssctu-students.pages.dev/?view=archive&semester=1&exam=internal-3).

<a href="https://ssctu-students.pages.dev/?view=archive&semester=1&exam=internal-3"><img src="https://github.com/user-attachments/assets/a6c647fd-10db-4be6-9a32-1af79222d06e" width="520" alt="SSCTU Papers Semester 1 archive with exam filters and the Internal 3 Engineering Mathematics paper"></a>

### Music by Relax

The Telegram Mini App has song search, a Now Playing screen, and an Up Next queue. [Try the bot in Telegram](https://t.me/Dudamusicbot) · [View the code](https://github.com/Subhamrogue/telegram-song-player-bot)

<a href="https://t.me/Dudamusicbot"><img src="https://github.com/Subhamrogue/telegram-song-player-bot/blob/main/docs/pulsewave-preview.png?raw=true" width="690" alt="Music by Relax Telegram Mini App player interface"></a>

## SSCTU Papers

A student-made question paper archive for B.Tech CSE & AI. Browse by semester, subject, or year, then preview or download available internal and external exam papers.

[![Open SSCTU Papers](https://img.shields.io/badge/Open-SSCTU%20Papers-E7C57A?style=for-the-badge&labelColor=58406E)](https://ssctu-students.pages.dev/)

## Telegram Bot Lab

I build Telegram bots with `aiogram`, `aiohttp`, `SQLite`, and `yt-dlp` for digital commerce, Mini App music playback, and in-Telegram bot creation.

| Build | Repository | What it does |
| :--- | :--- | :--- |
| 🎟️ **Coupon Selling Bot** | [telegram-coupon-seller-bot](https://github.com/Subhamrogue/telegram-coupon-seller-bot) | Digital coupon storefront with SQLite inventory, payment reference verification, and atomic code delivery. |
| 🎵 **Music by Relax** | [telegram-song-player-bot](https://github.com/Subhamrogue/telegram-song-player-bot) | Direct song-name search with a Telegram Mini App audio player, chat queues, and on-demand audio sending. |
| 🤖 **Telegram Bot Maker** | [telegram-bot-maker](https://github.com/Subhamrogue/telegram-bot-maker) | Bot factory inside Telegram supporting 10 live templates (Music, Coupon Store, Support, FAQ, Feedback, Notes, Polls, File IDs, Welcome, Echo), stats, and broadcasts. |
| ⭐ **Star Panel Referral Bot** | [Panelbot](https://github.com/Subhamrogue/Panelbot) | Referral & points reward bot (`python-telegram-bot` + SQLite) with dual-channel join verification, daily points, leaderboard, anti-cheat checks, and admin broadcast/stats. |

## Data Analysis

### [Telegram Bot Analytics — Portfolio Case Study](https://github.com/Subhamrogue/telegram-bot-analytics)

I used a **simulated week of Telegram bot activity** ([SQL + pandas + matplotlib repo](https://github.com/Subhamrogue/telegram-bot-analytics)) to explore three product questions. When is traffic highest? Where do coupon buyers drop off? What share of commands fail?

![Seven-day Telegram bot dashboard. 4,390 commands, 63.8% coupon conversion, and 0.77% failed commands. Saturday peaked at 790 commands.](./bot-analytics.svg)

The coupon funnel lost **600 users between opening an offer and starting checkout**, compared with **270** between checkout and redemption. In this scenario, I'd investigate the offer-to-checkout step first, then check whether the pattern holds by coupon and traffic source.

<details>
<summary><b>Explore the numbers behind the dashboard</b></summary>
<br>

| Mon | Tue | Wed | Thu | Fri | Sat | Sun | Total |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 480 | 520 | 610 | 570 | 680 | 790 | 740 | **4,390** |

| Metric | Calculation |
| :--- | :--- |
| Coupon funnel | 2,400 offer visitors → 1,800 checkout starts → 1,530 redemptions |
| Coupon conversion | 1,530 redemptions / 2,400 offer visitors = **63.8%** |
| Command failure rate | 34 failed commands / 4,390 commands = **0.77%** |

The funnel counts distinct users once per stage. The traffic chart and failure rate count command events.

</details>

## How I built it

- **Music by Relax.** Playback history and the upcoming queue serve different jobs. Previous follows the songs already played, while Next moves through the queue and can pick from related recommendations when autoplay is enabled.
- **Coupon Seller Bot.** I used SQLite for code inventory and made code assignment atomic. When an admin approves a payment reference, the bot allocates an unused code so overlapping approvals can’t claim the same one.
- **Telegram Bot Analytics.** I used SQL for funnel and command totals, then pandas and matplotlib to visualize the results. The coupon funnel counts distinct users at each stage, while command volume and failures count events.

## What I’m building now

**December 2026 · Music by Relax.** I’m refining search-to-play and queue navigation in the Telegram Mini App so a listener can find a track, play it, and move through listening history or upcoming songs. [Follow the project](https://github.com/Subhamrogue/telegram-song-player-bot).

## What I’m learning

I’m building on my Python and C fundamentals and practicing SQL, pandas, and data visualization through projects like the bot analytics case study.

## Contribution Snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Subhamrogue/Subhamrogue/snake-assets/snake-dark.svg">
  <img alt="Animated snake on my GitHub contribution grid" src="https://raw.githubusercontent.com/Subhamrogue/Subhamrogue/snake-assets/snake-light.svg">
</picture>

## Find me

I’m open to collaborating on Telegram bots, student tools, and small data projects. Open a repository issue for a project-specific idea, or say hi on Instagram.

[![GitHub](https://img.shields.io/badge/GitHub-58406E?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Subhamrogue)

[![Instagram @hyb.rog](https://img.shields.io/badge/Instagram-@hyb.rog-E7C57A?style=for-the-badge&logo=instagram&logoColor=white&labelColor=58406E)](https://www.instagram.com/hyb.rog/)
