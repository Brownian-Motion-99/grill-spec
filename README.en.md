[繁體中文](README.md) | **English**

# grill-spec

A Claude Code skill that grills developers before they build a new feature. It asks one question at a time until "what this feature should look like" is clear, then turns the answers into a spec document.

This skill never writes code. Instead, it makes the developer own the spec and the acceptance criteria. Above all, the developer decides:
- what must hold
- how costly it is to get wrong
- where external input comes in

Inspired by Matt Pocock's [grill-me](https://github.com/mattpocock/skills), with three differences:

1. **Answer first, then see the agent's recommendation.** Before asking, the agent writes its own answer to a log file, and compares answers after the developer replies. Wherever the two answers differ is what this session is really about.
2. **Questions come from a fixed six-layer mental model.** The question bank is in `skills/grill-spec/layers.md`.
3. **It produces a spec, not code.**

---

## Installation

### 1. Install as a plugin (recommended)

In Claude Code, run:

```
/plugin marketplace add Brownian-Motion-99/grill-spec
/plugin install grill-spec@grill-spec
```

Or in a terminal:

```sh
claude plugin marketplace add Brownian-Motion-99/grill-spec
claude plugin install grill-spec@grill-spec
```

After installing, restart Claude Code or run `/reload-plugins`.

### 2. Copy it manually

Copy the whole `skills/grill-spec` folder to `~/.claude/skills/grill-spec` (available in every project), or to `.claude/skills/grill-spec` inside a project (available in that project only).

---

## Spec document

grill-spec is meant for use **after the first round of the spec is written**, to tighten the spec or add new features. Its questions and the agent's recommendations rely on the spec document, and the conclusions are written back to it.

If **no spec document can be found** in the project (for example, when started in an empty directory), grill-spec won't start grilling. It tells the developer to write a first-round spec, then stops without creating any files.

If the project already has code: code only shows how things work now, not what must hold. In that case it suggests asking the agent to draft a spec from the code first, which becomes the first-round spec once the developer confirms it.

A first-round spec should cover at least:

- What to build, and what users will see
- Threat model: who the adversary is, and what must never happen
- Which roles and phases exist
- Which language or framework you plan to use

**What counts as a spec document**: a file at a location mentioned in `CLAUDE.md`, a PLAN, SPEC, DESIGN or ARCHITECTURE file under `docs/`, or the README, as long as it actually describes what the project is meant to do. An empty README, one with only headings, or one that only covers installation and running doesn't count. If your spec lives elsewhere, put its path in `.claude/grill-spec.md`.

---

## Starting

The skill only runs when the developer invokes it.

| Installed as | Command |
|---|---|
| plugin | `/grill-spec:grill-spec` |
| manual copy | `/grill-spec` |

You can describe the feature right after the command, for example:

```
/grill-spec Let the room host kick a player out of the room
```

If you don't, the first question will be: "When this feature is done, what will users see?"

---

## How a session works

### 1. Preparation (done by the agent)

- Read the project settings in `.claude/grill-spec.md` (if present).
- Find the spec document: files mentioned in `CLAUDE.md`, PLAN, SPEC, DESIGN or ARCHITECTURE under `docs/`, or the README.
- Check the threat model: if the spec doesn't say "how bad counts as broken", that's the first question.
- Read the code related to this feature: entry points, state, permission checks, outputs.
- Order the questions, tell the developer roughly how many there will be (usually 8–15), and which layers are skipped and why.

### 2. Each question

1. The agent writes its own answer to the log file before asking.
2. Each question is labeled with its layer, e.g. "(Layer 3: State)". No options are offered, because the options themselves would give the answer away.
3. **The developer answers.** If you don't know, make a guess anyway: where the guess is wrong is exactly the missing piece of your mental model.
4. The agent reveals its answer and compares it with yours:
   - **Match**: a brief confirmation, then the next question.
   - **Mismatch**: for factual questions (how the code works now), the code or an actual run settles who is right; for spec decisions, the trade-offs are laid out and **the developer decides**.
   - **The developer thought of something the agent didn't**: it says so explicitly and adjusts the remaining questions.
5. The conclusion of the question is recorded.

### 3. Wrapping up

When all questions are done, or when you say "let's stop here", the agent drafts a spec covering:

- Rules: what must hold
- Role × phase table: who may do what, and when
- New state: who creates it, who deletes it, and how
- Limits: the maximum, whether to cap it, and what happens past the cap
- Events that can't be refused (disconnects, time, external failures, restarts) and how each phase handles them
- Cases deliberately left unhandled, and why
- Acceptance criteria: sentences that can be turned directly into tests
- Open questions

Only after the developer approves is any of this written to the spec document.

## The six-layer mental model

| Layer | Asks | Answered by |
|---|---|---|
| 0 Output | When this feature is done, what will users see? | Developer |
| 1 Single function | What goes in, what comes out? | Agent explains |
| 2 Data flow | Where does an action start, where does it pass through, and whose screen does it end up on? | Developer |
| 3 State and lifecycle | What does the system remember? Who creates it, who deletes it? What if it's never deleted? | Developer |
| 4 Hidden platform rules | What do the language and runtime quietly do behind the scenes? | Agent adds |
| 5 Combination and scale | When two individually reasonable things multiply, how big can it get? | Developer |
| 6 The adversary's view | What if the input can be anything? What if someone breaks things on purpose? | Developer |

Layers 1 and 4 are covered by the agent and never asked, so layer numbers in the questions jump straight from 0 to 2.

This is intentional: keeping the numbers unchanged keeps them in sync with the developer's mental-model notes and each project's documents. The agent fills in these two layers when needed. For example, when it hits a platform trap, it tells the developer in one sentence: "Here, the platform quietly does X behind the scenes."

## Project settings (optional)

Put a `.claude/grill-spec.md` file in the project root to tailor the questions to the project. Where it conflicts with the skill's own instructions, the project settings win. It can include:

- Where the spec documents are
- Which roles and phases exist
- Numbers to multiply when calculating limits
- Known blind spots in this project

Example:

```markdown
# grill-spec project settings

## Spec documents
- Spec: docs/SPEC.md
- Mental-model notes: docs/mental-model.md
- Progress: docs/PROGRESS.md

## Threat model
- Adversary: players who modify the client code and send arbitrary messages
- Must never happen: a player sees another player's hand; the server crashes
- Acceptable: a malicious player ruins their own game

## Roles
Host, player, spectator, connection that hasn't finished joining

## Phases
Waiting, in game, scoring

## Limits
- At most 8 players per room
- A single message is at most 16 KB
- At most 200 rooms at the same time

## Known blind spots
- On reconnect, the old timer isn't cancelled
```

## Tips

- You can say "skip" or "let's stop here" at any time.
- For questions that need the code to answer, the agent tells the developer where to look (file, function, search keyword).
- For anything that can be observed by running it (DevTools, logs, running a command once), it asks the developer to "predict first, then look".
- The log file is at `$TMPDIR/grill-spec-<feature-name>.md`. Open it to confirm the agent's answer was written before the developer replied.
- Don't use Matt Pocock's `grilling` skill at the same time. `grilling` asks a whole round of questions at once with recommended answers attached, which is the opposite of how this skill works.
