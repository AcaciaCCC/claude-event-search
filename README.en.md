<div align="center">

# Claude Event Search (claude-event-search)

### Let Claude find the exhibitions and shows you'd want to see; you just pick from a list

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
![Claude desktop app](https://img.shields.io/badge/Claude_desktop_app-Scheduled-orange)
![UI language](https://img.shields.io/badge/UI-繁中%20%7C%20English-green)

[繁體中文](./README.md) · **English**

</div>

> Translated from the Traditional Chinese version. If the two differ, the Traditional Chinese page is authoritative.

A manually run Claude **scheduled task**: following your interests, area and transport rules, it searches for exhibitions, performances, talks, workshops and visits in the next 8 weeks, with prices, registration deadlines and directions, and writes them to a **list page**. On the page you press “Interested”, “Registered” or “Skip”; when you skip, you pick a reason, and the next search avoids similar events.

<p align="center"><img src="docs/images/list-en.jpg" width="640" alt="Illustration: the event list page, with the date on the left of each card and time, price, registration, place and directions on the right"></p>
<p align="center"><sub>Illustration (example data): the event list</sub></p>

---

## Contents

| | Section | In one line |
|---|---|---|
| 1 | [What's inside](#1-whats-inside) | One task, one list page |
| 2 | [Requirements](#2-requirements) | Claude desktop app; each run uses some of your usage |
| 3 | [Install](#3-install) | Download → publish the page → create the task → fill in your interests on the first run |
| 4 | [Settings](#4-settings) | UI language, interests, area, journal link |
| 5 | [How it works](#5-how-it-works) | Pick, register, and learn from “Skip” |
| 6 | [Scope](#6-scope-whats-not-included) | Prompt and page included; nobody's data |
| 7 | [Remove or modify](#7-remove-or-modify) | Turn off the task, change your interests |
| 8 | [FAQ](#8-faq) | Can I trust what it finds? |
| 9 | [Maintenance and issues](#9-maintenance-and-issues) | Occasional updates; reports welcome |
| 10 | [License](#10-license) | MIT |
| 11 | [Changelog](#11-changelog) | What changed in each update |

---

## 1. What's inside

| Part | Files | In one line | UI language |
| --- | --- | --- | --- |
| **Search task** | [`skill/`](skill/) | Searches by your settings, writes to the page, and turns your skips into preferences | 繁中・English |
| **List page** | [`web/event-list.html`](web/event-list.html) | Event cards sorted by date, with Interested, Registered and Skip | 繁中・English (switch at top right) |

---

## 2. Requirements

- **The Claude desktop app**: the task runs from its “Scheduled” feature.
- **A claude.ai account**: the list page is a private page (artifact) on claude.ai and keeps the events in its built-in database.
- **Uses some of your usage**: each run is one Claude conversation that searches the web.

---

## 3. Install

### 1. Download

```bash
git clone https://github.com/AcaciaCCC/claude-event-search.git
```

### 2. Publish the list page

In a conversation in the Claude desktop app, tell Claude:

```text
Publish web/event-list.html as an artifact, declaring the db and user capabilities.
```

Note the URL it gives you (`https://claude.ai/artifact/…`). Only you can see the page.

### 3. Create the task

```text
Create a manually run scheduled task from <folder>/skill/locales/en/SKILL.md named "Event search (run manually)".
```

You can also add it yourself under “Scheduled” in the left sidebar and paste in the `SKILL.md` content. To run it on a schedule (say, the 1st and 15th of each month), just say so when you create it.

### 4. First run

Under “Scheduled”, press “Run now”. The first time, it asks for the list page URL, your time zone, a bit about you, the events you want, and your area and transport rules, writes your answers into the task, and doesn't ask again.

---

## 4. Settings

### UI language

| Part | How to choose |
| --- | --- |
| Task | For English, create it from `skill/locales/en/SKILL.md`; the default `SKILL.md` is Traditional Chinese |
| List page | Switch with “中 / EN” at the top right (remembered); set `CONFIG.language` to `zh-Hant` or `en` to fix it, or leave the default `auto` to follow the browser |

### Settings in the task (asked on the first run)

| Setting | Meaning | Example |
| --- | --- | --- |
| List page | The URL from step 2 | `https://claude.ai/artifact/…` |
| Time zone | Time zone for dates and times | `Europe/London` |
| About me | A sentence or two, to judge fit | “I work in climate policy and love the arts” |
| Events I want | Kinds and topics | “Environmental exhibitions, new takes on traditional theatre, heritage walks, craft workshops” |
| Main area and transport | Where you can go and how much detail to give | “Reachable by metro; give station, exit and walking time” |
| Out-of-area exception | When to include events outside it | “Only if closely related to my work” |
| Suggested sources | Optional | “Example tickets, Example Museum” |

### Settings in the page (edit `CONFIG` before publishing)

| Setting | Meaning | Default |
| --- | --- | --- |
| `language` | UI language | `auto` |
| `journal` | Journal link (see below) | `false` |

### Optional: journal link

If you have your own journal task (say, a Claude task that checks in with you every morning and evening), set `CONFIG.journal` to `true`. Registered events then get two checkboxes, “Prepare notes the day before” and “Write up my thoughts that evening”, plus a “Date you'll go” reminder. The page only records your choices (database fields `prep`, `review`, `goDate`); **your own journal task does the actual reminding and writing by reading those fields**. If it writes links back to `prepNote` and `reviewNote`, the page shows them.

---

## 5. How it works

| Tab | What's in it | Buttons |
| --- | --- | --- |
| To pick | Newly found events | Interested / Skip |
| Interested | Sorted by date | Registered / Back to pick |
| Registered | Ones you're going to | Unregister; add notes |
| Attended | Registered events whose date has passed move here by themselves | — |
| Skipped | Ones you passed on | Back to pick |

- Each card shows the time, **price**, **registration deadline** (days left, colored as it nears), place and how to get there.
- “Skip” asks why (not my topic, too far, bad timing, too expensive, already seen, other). On the next run, the task turns these into “avoid” rules, shown at the top of the page.
- Events only seen on third-party sites, without an official page, are marked “⚠️ Not confirmed on an official page”.

---

## 6. Scope: what's not included

| | Contents |
|---|---|
| ✅ **Included** | The search task's full prompt (Chinese and English), the list page (Chinese and English) |
| ❌ **Not included** | Anyone's events or preferences (they live in your own claude.ai page database), the author's own interests and journal task |

The image in this README is an illustration with **example data**.

---

## 7. Remove or modify

- **Turn off**: under “Scheduled”, turn off or delete the task; delete the list page on claude.ai if you like.
- **Change interests or area**: edit the “Settings” table in the task, or tell Claude something like “add architecture exhibitions to my event search interests”.
- **Change the page's text**: it's all in `STRINGS` in `web/event-list.html`, Chinese and English side by side. Then ask Claude to publish it to the same URL.

---

## 8. FAQ

<details>
<summary>Can I trust what it finds?</summary>

The task must attach an official event page to every item, with the price and registration deadline; items only seen reposted are marked “Not confirmed on an official page”. Still, check the official page before you go.

</details>

<details>
<summary>Why does it sometimes find only a few events?</summary>

It adds at most 12 per run and prefers fewer, better matches. If nothing fits, it writes nothing, and it never makes events up.

</details>

<details>
<summary>Can I use it without the list page?</summary>

Yes. Tell the task on the first run that you have no page, and it lists the results in the conversation only.

</details>

---

## 9. Maintenance and issues

This is a tool the author uses, **not a full-time maintained product**:

- **Updates**: synced here from time to time after the author changes their own copy, and listed in the [Changelog](#11-changelog) at the bottom.
- **Issues**: read, but replies may be slow. Reports with your Claude version and the task's reply get looked at first.
- **Translations**: if the English reads oddly, or you'd like another language, PRs are welcome.

---

## 10. License

| Part | License | In short |
| --- | --- | --- |
| **Everything** | [MIT](./LICENSE) | Use, modify and sell freely; keep the LICENSE file |

---

## 11. Changelog

### 2026-11-28

- First release: the event search task and list page, in Traditional Chinese and English; the journal link is optional.
