# Claude-Workout

A Claude Code plugin that turns your coding session into a workout session.

While Claude processes a prompt, you do a set of push-ups. While Claude runs a long agent task, you do squats. Tiny chunks of effort woven into your normal workflow — the wait time you would otherwise spend doom-scrolling becomes useful volume.

> **Status:** work in progress. Design is finalized; implementation is pending.

## Why

Most home workout apps require you to context-switch out of what you are doing. Claude-Workout does the opposite: it lives inside Claude Code, dispenses one set at a time, and asks for nothing more than a quick `/workout-done` between prompts.

The plugin tracks what you have done, suggests progressive overload (or backs off if you missed reps), and rotates muscle groups based on weekly volume targets and recovery time.

## How it works

```
[ open Claude Code ]
   plugin generates today's workout based on history,
   equipment, and weekly volume targets

[ you write a prompt ]
   plugin shows: "Next: 10 push-ups"
   you do the set while Claude processes
   you confirm with /workout-done
   a rest timer beeps after ~90 seconds

[ next prompt ]
   plugin shows: "Next: 10 dumbbell curls @ 16 kg"
   ...

[ end of day ]
   plugin tracks what you did, adjusts tomorrow's plan
```

Two display modes:

- **preview** — the full plan is printed at session start, so you know what is coming
- **surprise** — only the next set is revealed, one at a time

You can switch between them with `/workout-mode`.

## Slash commands

| Command | What it does |
|---------|--------------|
| `/workout-setup` | First-run wizard: equipment, weekly volume targets, generation mode, display mode, rest timer |
| `/workout` | Show the current plan and where you are in the queue |
| `/workout-done [args]` | Mark the current set as done. Args depend on the exercise: `[reps] [weight_kg]` for standard sets, `[seconds]` for static holds. No args = completed at target |
| `/workout-skip [set\|exercise\|day]` | Skip the current set, the rest of an exercise, or close the day |
| `/workout-undo` | Undo the last `/workout-done` or `/workout-skip` |
| `/workout-mode [preview\|surprise]` | Switch display mode |
| `/workout-regen` | Regenerate today's plan |
| `/workout-equipment` | Add or remove equipment, which expands or shrinks the available exercise pool |
| `/workout-rest [seconds]` | Start a quick rest timer with audio cue |
| `/workout-stats` | Weekly summary: sets per body part vs target, recent sessions, most-used exercises |

## Workout generation

Two modes, configurable per user:

- **Heuristic** — fully local algorithm. Picks 1-2 body parts per day based on a freshness score (recovery time + weekly deficit), then assembles a balanced selection of compound and isolation exercises filtered by your available equipment. Deterministic, sub-100 ms, zero token cost.
- **LLM** — once per day, the plugin asks Claude itself to generate the plan based on the same context (history, equipment, targets). Falls back to the heuristic if the call fails or times out. Costs roughly one Claude prompt per day.

You choose the mode at first-run setup. You can change it anytime with `/workout-mode`.

## Equipment and exercises

The plugin ships with a curated database of exercises tagged by:

- equipment (bodyweight, dumbbell, barbell, cable, machine)
- body part (abs, arms, back, chest, legs, shoulders)
- primary and secondary muscles (17 fine-grained groups for selection variety)

When you configure your equipment, the plugin filters to exercises you can actually perform. Adding equipment later (`/workout-equipment add barbell`) immediately expands the pool for future generations.

Static holds (planks and similar) are handled separately: they use a duration in seconds instead of reps, with `/workout-done [seconds]` for logging.

## Progressive overload

If you complete a set cleanly at the target reps and weight, the plugin asks before the next session whether you want to step up (configurable step size for dumbbells; +1 rep for bodyweight; +5 s for static holds).

If you fail the last set or log a partial, the next session proposes a 10% deload. No nagging, no opinion-piece coaching — just a number that adjusts.

If you log an override (e.g., `/workout-done 8 18` meaning 8 reps at 18 kg instead of the target 10 at 16), the actual numbers are recorded and feed back into the progression logic.

## Data and persistence

All user data lives in `~/.claude-workout/` (Windows: `%USERPROFILE%\.claude-workout\`):

```
config.json          your settings (equipment, targets, modes, units)
state.json           today's plan and queue position
history/
  YYYY-MM-DD.json    one file per calendar day with all logged sets
```

This location is **global** across all Claude Code sessions — open Claude in any project folder and the plugin sees the same history. The data survives plugin reinstalls.

Weights are stored internally as integer grams (no floating-point drift). Display is configurable in kg or lb.

## Hooks

The plugin uses three Claude Code hooks:

- `SessionStart` — generates today's plan if it does not exist yet, otherwise reuses it
- `UserPromptSubmit` — prints a reminder of the next set before Claude processes your prompt
- `Stop` — optional, off by default — a gentle reminder at end of turn if a set is still pending

Hooks never block Claude. Any error is logged to stderr and the session continues normally.

## Installation

Coming soon. The plugin will be installable via Claude Code's plugin manager once it is published.

For now, this repository contains the design spec and will be the home of the implementation.

## Roadmap

- v0.1 — core plugin (heuristic mode), all slash commands, rest timer, persistence
- v0.2 — LLM mode with daily generation, fallback handling
- v0.3 — improved stats, optional web dashboard reading from `~/.claude-workout/history/`
- Later — additional exercise sources, custom user exercises, multi-user separation

## License

MIT.
