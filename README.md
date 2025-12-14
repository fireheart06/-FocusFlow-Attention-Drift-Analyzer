# -FocusFlow-Attention-Drift-Analyzer
FocusFlow is a small, visual tool that helps you see **how your attention actually moves** between tasks during the day. Instead of just counting hours, it highlights context switches – the jumps from deep work to meetings, from meetings to scrolling, and everything in between.

## Features

- 🎨 **Focus Ribbon** – A colorful timeline showing which task type had your attention at each moment.
- 🔄 **Transition Heatmap** – A matrix of how often you jump from one task type to another.
- 📊 **Narrative Summary** – Longest focus streak, most common jump, and breakdown by activity.
- 📁 **Excel Input** – Just upload a simple `focus_log.xlsx` file; no custom app needed.
- 🌈 **Clean, colorful plots** – Built with Matplotlib and Seaborn, readable at a glance.

## Input Format

Upload an Excel file with at least these two columns:

- `timestamp` – e.g. `2025-12-10 09:00` (any consistent block size, like 30 minutes).  
- `task_type` – e.g. `deep_work`, `shallow_work`, `meetings`, `admin`, `social_media`, `exercise`, `break`.

A small example is provided as `sample_focus_log.xlsx` in the repo.
## Why it’s useful

FocusFlow is meant to be a gentle mirror, not a judge. By visualising your longest focus streaks, your most common distraction paths, and your actual mix of activities, it gives you concrete ideas for reshaping your day: where to guard deep work, when to schedule breaks, and which transitions to watch more carefully.
