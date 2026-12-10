---
name: explore
description: Explore a problem space from a blank slate and generate multiple grounded, divergent ideas before committing to a direction. Use when the user starts an "exploration", wants ideas for delivering value quickly from existing capabilities, or specifies "ideas only".
---

# Explore

Divergent ideation **grounded** in what already exists. Widen the solution space around the user's goal so they can pick a direction before anyone plans, grills, or builds: stay **ideas only**.

## Process

### 1. Ground in reality first

Inspect the workspace before generating ideas: read `GLOSSARY.md` (if present), READMEs, interfaces or schemas, and recent commits. Finding facts is your job, not the user's: read the repo instead of interviewing them first.

Identify three things:

- **Primitives**: existing capabilities you can recombine cheaply.
- **Hidden assets**: data already collected, caches, tools, or adjacent workflows already sitting in the system.
- **Constraints**: rate limits, batch caps, latency, permissions, or missing inputs that separate cheap paths from expensive ones.

If there is no codebase, ground in the assets and constraints the user stated.

**Done when:** every primitive, hidden asset, and constraint you plan to use or work around is grounded in a specific file, interface, or line from the prompt.

### 2. Generate divergent ideas

Keep the user's stated outcome as the anchor. Address any direct questions or unknowns in the prompt, and evaluate the user's own starting idea as one candidate alongside genuinely **orthogonal** alternatives rather than minor variations on it.

Span the trade-off space across distinct angles, such as:

- **Fastest wedge**: deliver value quickly with minimal new build by recombining existing primitives.
- **Challenge the premise**: drop or invert an assumption in the prompt (an input, a manual step, who runs it, or when it runs).
- **Dedicated workflow**: a purpose-built path designed around the user's goal.
- **Bigger unlock**: a higher-value direction one step beyond the current constraints.

For every idea, give it a sharp name and cover three fields using the project's domain language:

- **Flow**: what happens end to end, citing specific primitives or hidden assets from Step 1.
- **Why it works**: the leverage or shortcut it exploits for the user's goal.
- **Catch**: the real constraint or risk it hits.

**Done when:** every open question in the prompt is addressed, the user's starting idea is accounted for, at least one idea challenges a premise in the prompt, and every idea has Flow, Why it works, and Catch tied to Step 1.

### 3. Present the map

Group the ideas by horizon (fastest to ship → biggest unlock) so the trade-offs scan at a glance. Below the ideas, surface any **shared primitives** underneath them: reusable building blocks that unlock multiple directions at once.

Close by naming the sharpest forks in the road (for example, fastest wedge vs. bigger unlock) and inviting the user to pick one or two directions to zoom into next. Present the trade-offs neutrally unless the user asks for a recommendation.

**Done when:** the response presents the grouped ideas, any shared primitives underneath them, and the forks to choose from next.
