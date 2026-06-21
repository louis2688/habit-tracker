# Forma — Habit Tracker

A beautiful habit tracking app with streaks, contribution heatmaps, statistics, and daily completion tracking.

Built with **Next.js**, **TypeScript**, **shadcn/ui**, **Tailwind CSS**, and **Zustand**.

Inspired by [Square UI Habit Tracker](https://square-ui-habit-tracker.vercel.app/).

## Credits

This project is based on the **Habit Tracker** template from [Square UI](https://square.lndevui.com) by **[ln-dev7](https://github.com/ln-dev7)** (lndev-ui).

| Resource | Link |
| --- | --- |
| Live demo | [square-ui-habit-tracker.vercel.app](https://square-ui-habit-tracker.vercel.app/) |
| Source template (Radix UI) | [square-ui/templates/habit-tracker](https://github.com/ln-dev7/square-ui/tree/master/templates/habit-tracker) |
| Source template (Base UI) | [square-ui/templates-baseui/habit-tracker](https://github.com/ln-dev7/square-ui/tree/master/templates-baseui/habit-tracker) |
| Design | [@ln_dev7 on X](https://x.com/ln_dev7) |
| Square UI collection | [square.lndevui.com](https://square.lndevui.com) |

Design, layout, and UI patterns are credited to the original author. This repo is a personal implementation with localStorage persistence and minor fixes.

## Features

- **Today view** — Check off habits, see progress, active streaks, and mini heatmaps
- **Statistics** — Completion rates, best streaks, day-of-week charts, full-year heatmaps
- **Streaks** — Track consecutive days for each habit
- **Contribution heatmap** — GitHub-style activity grid per habit
- **Dark mode** — System-aware theme toggle
- **Persistence** — Habits and completions saved to localStorage

## Getting Started

Requires Node.js 20.9+.

```bash
nvm use
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Tech Stack

- Next.js 16
- TypeScript
- shadcn/ui (Radix UI)
- Tailwind CSS v4
- Zustand
- date-fns
- Lucide React
