<h1 align="center">Secy</h1>

<p align="center"><strong>Your website's own secretary, ready in minutes.</strong></p>

<p align="center">
A drop-in AI assistant for small-business websites: it answers visitors' questions from
your own notes, takes messages and emails them to you, books appointments, and knows
when you're open. Upload one folder, paste one line, and it takes on your site's look.
</p>

![Secy](docs/screenshots/marketing-home.png)

<p align="center"><a href="https://secy.net/demo/"><strong>View the live demo →</strong></a></p>

> **This is a public showcase of the project.** It's here to show what Secy does — the
> application source itself is private. The live site and demo at
> [secy.net](https://secy.net) are real and running; this repo is a record of the product,
> not the code behind it.

---

## What it is

Secy is a chat assistant a business owner adds to a website they already have. It is one
folder of plain PHP that runs on ordinary shared hosting, plus a single `<script>` line;
there is no account to open with us and nothing to install on a server. The owner writes
what the assistant should know in plain text files, connects their own AI account, and
the assistant answers visitors from those files and nothing else.

Conversations, messages and settings stay in a small database inside Secy's own folder on
the owner's server. Nothing passes through a Secy service, and the AI bill goes straight
from the provider to the owner with nothing added.

## Features

- **Answers from your files** — plain text notes are its whole briefing; it is told to say it doesn't know rather than guess at prices or make promises
- **Takes messages** — name, phone or email and what they need, kept in an inbox and emailed to you with the visitor set as the reply-to
- **Appointments** — visitors pick a time from your availability, or request one for you to confirm; busy times come from a private calendar link, and confirmations carry a calendar file
- **Knows your hours** — weekly hours, breaks and closed days; after hours it can keep answering, show a message form, or step aside
- **Matches your site** — copies the site's font, accent color and light or dark look, with a live preview on your own home page
- **Movable chat button** — a visitor can drag it out of the way; the chat opens toward the middle of the page from wherever it sits
- **Your choice of AI** — Anthropic (Claude), OpenAI (GPT), OpenRouter, Ollama on your own server, or any OpenAI-compatible service, with your own key
- **Try before visitors do** — ask a test question and compare two models side by side, with time and cost per answer
- **Spending limits** — a daily answer cap and per-visitor limits keep a busy day, or a prankster, from running up the AI bill
- **Private by design** — chats are deleted on your schedule, and card numbers and passwords are blanked before anything is saved
- **WordPress plugin** — the same assistant inside the WordPress admin, signed in through WordPress (in testing, not yet released)

## The chat on your site

The demo business is Copperline Plumbing, which is made up. Its assistant was given three
short text files: about the company, services and prices, and policies.

![The assistant answering on the demo site](docs/screenshots/widget-answer.png)
<p align="center"><sub>Chat — a price and the opening hours, answered from the owner's files</sub></p>

<table>
<tr>
<td width="68%"><img src="docs/screenshots/widget-moved.png" alt="The chat dragged to the top left"><br><sub>Movable — dragged to the top left, the chat opens downward and to the right</sub></td>
<td width="32%"><img src="docs/screenshots/widget-phone.png" alt="The chat on a phone"><br><sub>Phone — full screen, offering open times for a visit</sub></td>
</tr>
</table>

## The owner's pages

Everything is set up from a handful of pages, written for someone who has never used an
AI service before.

![Overview](docs/screenshots/admin-overview.png)
<p align="center"><sub>Overview — messages waiting, answers used today against the daily limit, and estimated cost</sub></p>

<table>
<tr>
<td width="50%"><img src="docs/screenshots/admin-messages.png" alt="Messages"><br><sub>Messages — what visitors left, from the form or taken by the assistant</sub></td>
<td width="50%"><img src="docs/screenshots/admin-appointments.png" alt="Appointments"><br><sub>Appointments — requests waiting for the owner to confirm or decline</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/admin-knowledge.png" alt="Knowledge"><br><sub>Knowledge — the files the assistant answers from, each with an on/off tick</sub></td>
<td width="50%"><img src="docs/screenshots/admin-file.png" alt="Editing a knowledge file"><br><sub>Editing a file — plain text, written the way you'd brief a receptionist</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/admin-look.png" alt="Assistant and look"><br><sub>Look — name, greeting, tone and colors, with a live preview on the site's home page</sub></td>
<td width="50%"><img src="docs/screenshots/admin-hours.png" alt="Business and hours"><br><sub>Hours — opening hours and breaks, in the business's own time zone</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/admin-ai.png" alt="AI and limits"><br><sub>AI — pick a provider, paste a key, and choose from the models it finds</sub></td>
<td width="50%"><img src="docs/screenshots/admin-try.png" alt="Try it"><br><sub>Try it — a test question, with how long the answer took and what it cost</sub></td>
</tr>
</table>

![Chats](docs/screenshots/admin-chats.png)
<p align="center"><sub>Chats — every conversation can be read, and is deleted after the number of days the owner sets</sub></p>

## In WordPress

The plugin puts the same pages inside the WordPress admin and adds the chat to every page
of the site. Its bundled libraries are renamed at build time, so another plugin's copy of
the same library can't break it.

![Secy inside the WordPress admin](docs/screenshots/wordpress.png)
<p align="center"><sub>WordPress — the Overview page for a made-up bakery, under its own menu item</sub></p>

## Pricing

| | Free | Pro |
|---|---|---|
| **Price** | $0 | Coming soon |
| Answers from your own files | ✓ | ✓ |
| Messages, emailed to you | ✓ | ✓ |
| Opening hours and after-hours modes | ✓ | ✓ |
| Appointments, with calendar invites | ✓ | ✓ |
| Matches your site, with live preview | ✓ | ✓ |
| Spending limits and model picker | ✓ | ✓ |
| "Secy" link in the chat | Shown | Removed |
| Websites | One | More than one |
| Updates and email support | — | A year per license |

You pay your AI provider directly, at their prices. Secy adds nothing to that bill.

## Built with

PHP 8.2+ · SQLite · vanilla JavaScript (Shadow DOM widget) · Symfony Mailer ·
sabre/vobject · Guzzle · Anthropic, OpenAI, OpenRouter & Ollama (BYOK) · PHPUnit ·
PHP-Scoper (WordPress build)

## Contributors

- [rocketskatesninja](https://github.com/rocketskatesninja): creator and maintainer
- Claude, by [Anthropic](https://www.anthropic.com): code, tests and documentation,
  written with [Claude Code](https://claude.com/claude-code)

## License

**All rights reserved.** This repository is for demonstration and reference purposes
only — it is not open source. You may not copy, reuse, redeploy, or redistribute this
code, in whole or in part, without prior written permission.

---

<p align="center"><sub>© 2026 Punchlist Labs. All rights reserved.</sub></p>
