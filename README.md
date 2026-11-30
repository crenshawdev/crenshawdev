# John Crenshaw

I'm a software engineer and architect. These days I work on open source tools for Linux and AI-assisted development.

I spend a lot of time working with coding agents. Decisions get lost between sessions, a small change grows beyond what was asked for, and checking the work can become a project of its own. Much of what I'm building here deals with those problems.

I care about whether the result works, what it takes to maintain, and whether someone else can understand it well enough to use it. That includes the documentation: how to get started, what the settings change, what happens to your data, and where the limitations are.

## The Foundation

![The Foundation](https://raw.githubusercontent.com/crenshawdev/foundation/main/assets/foundation/foundation-banner.png)

The Foundation is the family of tools I'm building for AI-assisted development. They hold up the work around a coding agent: the design, the plan, the history, the cost and the context are recorded and there when you need them, and otherwise they stay out of your way. The Claude Code plugins install from one marketplace, `crenshawdev/foundation`. Terminus is a standalone binary with its own installer.

### Seldon

A Claude Code plugin that does the design work before Cadence builds anything.

It interviews you about what you want to build, then writes a brief, a PRD, an architecture spine and a set of epics. The boundaries are fixed before any code is planned, so each Cadence phase comes out small.

[Repository](https://github.com/crenshawdev/seldon)

Cadence, Seldon, Headroom and burnrate are Claude Code plugins, and all four install from [Foundation](https://github.com/crenshawdev/foundation), one marketplace that points at each plugin's own repository.

```
/plugin marketplace add crenshawdev/foundation
```

### Cadence

A Claude Code plugin for a single developer working on software they expect to maintain.

Cadence keeps requirements, decisions, plans and results in the repository. Planning, implementation and review happen in separate contexts, and a new session can pick up from the recorded project state.

Testing gets an agreed scope and a stopping point. The checks need to establish something useful, run unattended, and justify the effort they add.

[Documentation](https://crenshawdev.github.io/cadence/) · [Repository](https://github.com/crenshawdev/cadence)

### Seldon

A Claude Code plugin that does the design work before Cadence builds anything.

Seldon interviews you about what you want to build, then writes a brief, a PRD, an architecture spine and a set of epics. Cadence builds each epic as a phase, and because the boundaries are fixed first, the phases come out small.

[Repository](https://github.com/crenshawdev/seldon)

### Terminus

A local archive of Claude Code sessions, so the discussion behind a decision is still available when you need it.

By default, Terminus keeps the complete transcripts, including tool calls and their output. You and Claude can search that history and retrieve the original turns. It uses text search, with no embeddings or model calls of its own.

You control which projects it reads, how long it keeps sessions, and how much archived text it returns to Claude.

[Documentation](https://crenshawdev.github.io/terminus/) · [Repository](https://github.com/crenshawdev/terminus)

### burnrate

A dashboard of your Claude Code token usage by project, model, command, session and rate-limit window. It reads local transcripts and writes one self-contained HTML file you can open in your browser.

[Repository](https://github.com/crenshawdev/burnrate)

### Headroom

A Claude Code mod that reminds you to `/clear` when your session's context fills past a point you choose. The reminder is a toast that stays out of the transcript, so it costs no tokens, and Headroom never runs `/clear` for you.

[Repository](https://github.com/crenshawdev/headroom)

### Headroom

A reminder to `/clear` when a session's context fills past a point you choose.

The reminder is a toast that stays out of the transcript, so it never reaches the model and costs no tokens. Headroom never runs `/clear` for you.

[Repository](https://github.com/crenshawdev/headroom)

## Linux desktop

**[Tempest](https://github.com/crenshawdev/tempest)** is a weather applet for COSMIC. It includes current conditions, hourly and seven-day forecasts, a 24-hour meteogram, weather alerts, air quality and multiple locations, with support for regional data sources.

**[weathervane](https://github.com/crenshawdev/weathervane)** is the Rust library behind Tempest. It handles weather, air quality, pollen, alerts and provider differences, returning consistent Rust types. The application decides how to handle its interface, polling and configuration.

**[PowerCurve](https://github.com/crenshawdev/powercurve)** is a Linux power-management daemon compatible with `power-profiles-daemon`. It provides power profiles and optional hwmon fan control, with configurable curves, hysteresis and thermal protection. Fan control depends on what the hardware exposes.

## Writing and discussion

I write about software engineering, AI and open source at [jcrenshaw.dev](https://jcrenshaw.dev/writing).

You can also find me on the [jcrenshaw.dev Discord](https://jcrenshaw.dev/discord).
