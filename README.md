# Quest System

> A Solo Leveling-inspired life gamification app. The system issues daily quests across fitness, gym, diet, sleep, hygiene, and learning - complete them within 24 hours to earn points that convert into real money you let yourself spend, or fail and watch the money lock itself away into a savings account you've committed not to touch.

A single-file vanilla HTML/CSS/JS app. No build step, no backend, no dependencies beyond Chart.js loaded from a CDN. Just open `index.html`.

![rank E badge, dark UI, quest cards with countdown timers]

---

## Motivation

I kept noticing the same pattern: I'd plan a perfect week - workouts, leetcode, reading, sleep, clean eating - and by Wednesday everything would have quietly slid. There was no cost to skipping anything. The to-do list didn't fight back.

I wanted something that did fight back. Something that:

1. **Issued the day's work to me**, not the other way around. I shouldn't have to decide what counts.
2. **Made consequence visible.** A missed workout shouldn't just disappear from the list - it should hurt.
3. **Connected discipline to real money.** Every behavioral change framework I trust (Atomic Habits, behavioral econ in general) says you need a tangible reward, and ideally a tangible penalty.
4. **Got harder as I got better.** Doing 10 push-ups at month six shouldn't pay the same as 10 push-ups at week one.
5. **Felt good to use.** I wanted opening it to feel like checking in with the System from Solo Leveling - sharp, clean, slightly intimidating.

So I built it.

## The core idea

Three loops compose the system:

**The daily loop.** Every day at first launch, the system rolls 5-6 daily quests covering the non-negotiables: conditioning, hygiene, diet, sleep, reading, and (on non-rest days) gym. These have a 24-hour timer. Failure costs points and locks money.

**The opt-in loop.** Each day a fresh batch of side quests appears - coding (easy/medium/hard tiers), sports (swimming, badminton, cycling), discipline drills (cold shower, digital detox), creation (project work, skill learning). You choose which to accept. Decline freely. But once accepted, the same 24h/penalty rules apply.

**The progression loop.** Every point earned counts toward your rank: E → D → C → B → A → S. Every rank unlocks a higher difficulty multiplier - at rank D, daily conditioning is 15 reps and 1.5km; at rank C it's 20 and 2km; at rank S it's 40 and 4km. The system grows with you.

## The economy

| Conversion                  | 1 point = ₹0.10   |
| --------------------------- | ----------------- |
| Rank E daily total possible | ~370 pts ≈ ₹37    |
| Rank S daily total possible | ~1,480 pts ≈ ₹148 |

100 points = ₹10. Calibrated so a fully-cleared day at base rank earns enough for a small treat (chai, snack, small purchase) but consistency over weeks compounds into something meaningful. Failing a quest deducts 50% of its value from points and moves the equivalent rupees from your wallet into a "Locked" balance - the app tracks the number; you commit to actually transferring that amount into a savings account, fixed deposit, or stock you don't touch. The honor system does the heavy lifting; the app just keeps score honestly.

## Features

* **6 daily quest categories** generated automatically: Conditioning, Hygiene, Diet, Sleep, Knowledge, and Gym (rotates Push/Pull/Legs/Rest on a 7-day cycle)
* **18 side quests** across coding, sports, discipline, skill, and life - refreshed daily, opt-in only
* **Rank-based difficulty scaling** - multipliers from 1.0× at rank E up to 4.0× at rank S
* **Live 24-hour countdown** on every quest card, urgent state at < 3h remaining
* **Penalty mechanic with locked savings** - visible bookkeeping for the consequences of failure
* **Analysis dashboard** with 4 Chart.js visualizations: points by category (donut), last 7 days (stacked bar), 14-day cumulative trend (line), and daily-vs-side mix (donut)
* **Streak tracking** - consecutive days with at least one daily quest cleared
* **Local-only persistence** via `localStorage` - your data never leaves your machine
* **JSON export** for backups
* **Solo Leveling-inspired UI** - Cinzel display font, sharp angular borders with glowing accents, rank badges that change color as you climb

## Tech & design decisions

**Why a single HTML file?** The point of the app is friction-free use. I don't want a build step between me and my workout. One file means one click to open. It also makes the GitHub repo easy to read end-to-end - every line is in one place.

**Why vanilla JS over React?** Same reason. The app's complexity doesn't justify the toolchain. State is one object in localStorage; rendering is a few `innerHTML` calls; reactivity is a manual `render()` after every action. ~1,500 lines total. Refactoring into React would have made it harder to publish, not easier.

**Why localStorage?** Zero infrastructure. The data is yours and only yours. If I ever want sync across devices it's a real architectural change, not a gradual migration - but the value of having a working app today beat the value of being future-proof.

**Why scale by rank, not by day count?** Day count rewards just showing up; rank rewards actually completing things. If you skip every quest for 50 days, you should still be doing 10 push-ups, not 30. The multiplier ties difficulty to demonstrated capability, which is the right invariant.

**Why opt-in side quests?** I noticed in v1 that getting 5 mandatory quests every day created either burnout (do all of them poorly) or learned helplessness (ignore them all). Splitting into "non-negotiable basics" and "bonus opportunities you commit to" maps better to how discipline actually works.

**Why the Solo Leveling aesthetic?** The visual language of "the System" - glowing rank insignia, sharp blue notifications, the feeling of being tracked by something impassive - is exactly the emotional register I wanted. The app should feel like an external authority issuing duties, not a friend nagging you.

## Build process & what I learned

I built this in two passes.

**Pass 1** was a working MVP - five quest categories, simple penalty system, single page, history list. About 3 hours from scratch to deployed. It worked, but several things felt off after a week of use:

* The points-to-rupees ratio (1pt = ₹0.50) made completing a single quest feel disproportionately rewarding, killing the long-term motivation curve
* Difficulty scaled by raw day count, which meant my workout got harder even on days I did nothing
* All quests were mandatory, so I'd routinely fail half of them
* There was no way to see how I was actually doing over time

**Pass 2** was the rewrite. I:

1. Recalibrated the economy to 1pt = ₹0.10 - making daily totals feel earned, not gifted
2. Replaced day-based scaling with rank-based scaling and a multiplier table
3. Split mandatory daily quests from opt-in side quests, with clean accept/decline flow
4. Added the analysis page with Chart.js for actual feedback
5. Expanded daily coverage to include hygiene, diet macros, and sleep - the boring foundational stuff
6. Added difficulty tiers to coding side quests (easy/medium/hard)

The biggest debugging lesson: **expiry checking has to be defensive about state shape**. A quest in the failed array still has its old `expiresAt` from when it was active, and if you sloppily reuse iteration logic you can re-fail the same quest forever. I split active vs. resolved quests into different arrays early, which made every later interaction simpler.

The biggest design lesson: **showing the locked savings balance prominently in the header** is what made the penalty mechanic actually work emotionally. When it was hidden in a stats panel I'd ignore it. When it sat next to my wallet balance, growing red, I felt it.

## Running it

**Easiest:** download `index.html` and double-click it. It opens in your default browser and works fully offline (Chart.js is cached by the browser after first load).

**Local server (optional):**

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

**Footer controls:**

* `CHANGE NAME` - update your hunter name
* `FORCE REFRESH` - re-roll today's quest set (testing only)
* `EXPORT` - download all your data as JSON
* `RESET ALL` - wipe everything and start fresh

## Configuration

All tunables live at the top of the `<script>` block:

```js
const POINTS_TO_RUPEES = 0.1;        // economy ratio
const QUEST_DURATION_HOURS = 24;     // expiry window
const FAIL_PENALTY_RATIO = 0.5;      // % of points lost on failure
```

You can also edit:

* `RANKS` - point thresholds and difficulty multipliers per rank
* `GYM_ROTATION` - change the 7-day push/pull/legs/rest pattern
* `SIDE_QUEST_POOL` - add your own side quests (the app will draw from this pool daily)
* The `generateDaily*` functions - tune what each daily quest contains

## File structure

```
quest-system/
├── index.html       # the entire app (HTML + CSS + JS)
├── README.md        # this file
└── DEV_NOTES.md     # personal build walkthrough (not for portfolio reading)
```

## Roadmap

* Streak bonuses (×1.2 multiplier after 7-day streak, ×1.5 after 30)
* Weekly bosses - multi-day quests that pay big
* Custom quest creation
* Optional Electron wrapper for a real desktop app
* Cloud sync via Firebase or Supabase (only if I actually need it across devices)
* Sound effects on completion
* Configurable diet targets (the 1800 cal / 100g protein numbers should adapt to user)

## Credits

* Inspired by the worldbuilding and System aesthetic of **Solo Leveling**
* Charts powered by **Chart.js**
* Fonts inspired by fantasy RPG and dungeon-system UI design language
* Built entirely in vanilla HTML, CSS, and JavaScript

## License

MIT - fork it, modify it, run your own version. If you ship something cool with it, I'd love to see it.
