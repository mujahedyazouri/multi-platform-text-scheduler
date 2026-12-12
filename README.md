# Multi-Platform Text Scheduler

`🟢 In production — used on my own channels`

One weekly content plan becomes platform-ready posts for Threads, X, Bluesky and LinkedIn, each within its own limits and tone, scheduled at fixed daily slots.

## The problem

Text platforms reward consistency, but writing four versions of every post every day is tedious, and each platform has different limits and audiences.

## What it does

- Weekly calendar generated from the brand's content
- Per-platform versions (length limits, links, hashtags)
- AI-content declaration where the platform supports it
- Fixed daily slots, refilled every week
- Duplicate check before scheduling

## How it works

![Architecture](architecture.svg)

1. The week's content is pulled from the content table.
2. Each platform gets its own version.
3. Existing scheduled posts are checked to avoid duplicates.
4. Posts are placed in fixed daily slots.
5. The scheduler publishes them.
6. A weekly job refills the next week.

## Stack

`Metricool` · `n8n` · `LLM API`

## Results

- Runs the Inward Shift Threads, X and Bluesky accounts


---

## Want this for your business?

I build this kind of system end to end: design, build, testing, handover and support. Every build is customised to your tools, your language (Arabic / English) and your process.

| | |
|---|---|
| 🌐 Website & AI assistant | [mujahedyazouri.com](https://mujahedyazouri.com) |
| 🟢 Fiverr | [fiverr.com/mujahedyazouri](https://www.fiverr.com/mujahedyazouri) |
| 🟩 Upwork | [Hire me on Upwork](https://www.upwork.com/freelancers/~01900f72b7b37ce03d) |
| 🟠 خمسات | [khamsat.com/user/mujahedyazouri](https://khamsat.com/user/mujahedyazouri) |
| 🔵 مستقل | [mostaql.com/u/mujahedyazouri](https://mostaql.com/u/mujahedyazouri) |
| 💼 LinkedIn | [in/mujahed-yazouri](https://www.linkedin.com/in/mujahed-yazouri) |
| ✉️ Email | contact@mujahedyazouri.com |

> This repository is a **showcase**. The production workflows, prompts, credentials handling and client-specific logic are not published.
