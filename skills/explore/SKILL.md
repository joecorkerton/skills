---
name: explore
description: Explore a problem space from a blank slate and generate multiple grounded, divergent ideas before committing to a direction. Use when the user starts an "exploration", wants to brainstorm ways to deliver value quickly from existing capabilities, asks for multiple ideas or options, or says "blank slate" or "ideas only".
---

# Explore

Divergent ideation **grounded** in what already exists. Widen the solution space before anyone commits to a direction, and stay **ideas only**: no specs, no code, and no premature plan.

## Process

### 1. Ground in reality first

Before generating a single idea, inspect what exists in the workspace: `GLOSSARY.md` (if present), READMEs, interfaces or schemas, recent commits, and live capabilities. Finding facts is your job, not the user's—read the repo instead of interviewing them first.

Hunt for three things:

- **Existing primitives** you can recombine cheaply.
- **Hidden assets** already sitting in the system (data already collected, caches, tools, adjacent workflows).
- **Hard limits** (rate limits, batch caps, latency, permissions, missing inputs) that shape what is fast vs. expensive.

If there is no codebase, ground in the constraints and assets the user stated.

**Done when:** you can name the specific capabilities, hidden assets, and real constraints your ideas will build on or work around.

### 2. Widen the space across orthogonal angles

Generate multiple **radically different** directions rather than variations on the user's starting idea. Cover at least these four angles:

- **Fastest wedge**: deliver value in days with minimal new build (a packaged workflow, thin wrapper, internal concierge tool, or repackaging what already exists).
- **Challenge the premise**: drop or invert an assumed step in the user's prompt (eliminate a manual input, flip who runs it, shift one-off work to continuous).
- **Purpose-built**: a dedicated workflow or native surface where the target user already works.
- **Ambitious unlock**: a higher-value capability one step beyond what the current system supports.

Group ideas by angle or horizon (fastest to ship → biggest unlock) so the trade-off space is scannable at a glance.

For each idea, give it a sharp name and cover three things tightly, using the project's domain language (`GLOSSARY.md`):

- **Flow**: what happens end to end, tied to concrete primitives from Step 1.
- **Why it works**: the specific leverage, shortcut, or hidden asset it exploits.
- **Catch**: the real limit, bottleneck, or risk it runs into.

**Done when:** every idea could only have been written for _this_ system, and at least one directly questions the user's starting premise.

### 3. Surface the shared primitives

Look across your ideas and pull out:

- **Shared building blocks**: the 2–4 underlying primitives that unlock multiple directions at once.
- **Cross-cutting multipliers**: packaging, output shape, or UX moves that make _any_ chosen direction more actionable.

Good exploration leaves the user with a map of leverage points, not a flat menu.

### 4. Hand back the map

Stop at ideas. Point to the sharpest forks in the road (e.g. fastest wedge vs. zero-effort unlock) and invite the user to pick one or two to zoom into next. Hold off on picking a single winner unless asked, and save grilling, prototyping, and planning for once a direction is chosen.
