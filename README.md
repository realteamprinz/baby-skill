<div align="center">

# baby.skill 👶

**Your baby, remembered. Your parenting co-pilot.**

It learns what makes YOUR baby laugh, sleep, and stop crying.
Not generic advice. YOUR baby's data. YOUR baby's patterns.

You don't get a manual when they're born. Now you do.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-compatible-blue)](https://clawhub.ai)
[![Hermes](https://img.shields.io/badge/Hermes-compatible-purple)](https://github.com/NousResearch/hermes-agent)

</div>

---

> ⚠️ **Not medical advice.** This skill helps with daily routines, not diagnosis. Call your pediatrician for health concerns. Always.

---

## What It Does

1. **Tell it about your baby** — reactions, preferences, what works, what doesn't
2. **It builds a profile** — soothing playbook, sleep patterns, feeding rhythm, entertainment map
3. **Ask it anything** — "What usually helps her sleep?" → ranked list from YOUR data
4. **It learns** — every interaction makes it smarter about YOUR specific baby

## Install

```bash
# OpenClaw
clawhub install realteamprinz/baby

# Hermes Agent
hermes skills install baby-skill

# Claude Code
cp -r baby-skill/ ~/.claude/skills/
```

## The Soothing Playbook

The killer feature. baby.skill builds a ranked list of what calms YOUR baby:

```
🏆 Soothing Playbook for Emma (3 months)
Updated: today

1. Bouncing on yoga ball     — 85% success (34/40 times)
2. White noise (dryer sound) — 78% success (28/36 times)
3. Driving in car            — 95% success (19/20 times) ⚠️ not practical at 3am
4. Nursing                   — 70% success (depends on hunger)
5. Dad walking + humming     — 65% success (better after 6pm)
6. Swaddle + pacifier        — 40% success (she's starting to fight the swaddle)
```

This list doesn't exist in any book. It only exists in YOUR data.

## Core Features

### Baby Profile Building
Records everything about your baby — sounds they love, sleep associations, food preferences, personality traits, milestone dates — in a structured, searchable, growing profile.

### Interactive Soothing Mode
When your baby won't stop crying, it checks the time of day, recent feeding/sleep data, and gives you ranked suggestions based on what has actually worked before.

### Pattern Detection
Spots trends you might miss: schedule shifts, dropped feedings, sleep regression signals. Frames everything as observations, never diagnoses.

### Multi-Caregiver Sync
Mom, Dad, Grandma, Babysitter — everyone accesses the same profile. One source of truth for "when did she last eat?"

### Memory That Grows
Every session builds on the last. It never starts from scratch. The more you use it, the smarter it gets about YOUR baby.

## Part of the Family

- 👶 **[baby.skill](https://github.com/realteamprinz/baby-skill) ← You are here** — Core parenting co-pilot (all ages 0-3)
- 🍼 [newborn.skill](https://github.com/realteamprinz/newborn-skill) — 0-3 months: survival mode
- 🧒 [infant.skill](https://github.com/realteamprinz/infant-skill) — 3-12 months: discovery phase
- 🚀 [toddler.skill](https://github.com/realteamprinz/toddler-skill) — 1-3 years: chaos mode

> All age-stage skills inherit from [baby.skill](https://github.com/realteamprinz/baby-skill).
>
> Full directory: [awesome-baby-skills](https://github.com/realteamprinz/awesome-baby-skills)

---

*Built by [@realteamprinz](https://github.com/realteamprinz) · Part of [awesome-baby-skills](https://github.com/realteamprinz/awesome-baby-skills)*
