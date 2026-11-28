# research-companion

A research-partner skill for Claude and other AI agents. Bring it an idea or an experiment: it helps you think the idea through, writes experiments up so anyone can follow them, and keeps track of everything, with names that never change.

```mermaid
flowchart LR
    E["Explore<br/>talk an idea through"] --> X["Experiment<br/>plan, run, analyse"]
    X --> D["Decide<br/>keep, park, or drop"]
    D -. "next idea or test" .-> E
    E --> LOG[("Research log<br/>ideas · experiments · journal · glossary")]
    X --> LOG
    D --> LOG
```

## What it does

### 1. Explore an idea

- Repeats your idea back in one sentence with a small sketch, so you both mean the same thing.
- Asks one question at a time (problem, mechanism, success, scope, constraints) and gives its own view, including honest pushback.
- Checks prior work when it can, lists the assumptions, and flags the riskiest one.
- Ends with an idea card: the claim, the riskiest assumption, and the cheapest test, with a prediction written down before anything runs.
- Parks side ideas in the log, so the current thread keeps going.

### 2. Write up experiments

One report per experiment, updated as it moves from planned to running to done. Same layout every time:

| Section | What's in it |
|---|---|
| TL;DR | Question, answer with the key number, confidence |
| Question and prediction | The prediction is written before running |
| Method | What was proposed vs. what actually ran |
| Results | Figure first, then observed facts with units and spread |
| Analysis | Prediction vs. outcome, signal vs. noise, fairness, failure cases |
| In plain words | One paragraph a colleague outside the field can follow |
| Decision and next step | What it means for the idea |

### 3. Track the research

Everything lands in a research log:

```
research-log/
  INDEX.md        map of ideas and experiments, what's active, tables
  GLOSSARY.md     one fixed name per concept, with its meaning
  JOURNAL.md      dated entries, newest first
  ideas/          one idea card per idea: I-001, I-002, ...
  experiments/    one report per experiment: E-001, E-002, ...
  figures/
```

- When the agent can write to your project (Claude Code, or a connected folder), the log is plain markdown you can commit next to your code.
- Otherwise it lives in a single document.
- Each research chat opens with a short "where we left off".

### 4. Names stay fixed

- Every concept gets one name, recorded in the glossary with its meaning in plain words.
- That exact name is used everywhere: chat, files, figure labels, symbols. No synonyms.
- The first mention in each reply comes with a short reminder, e.g. "contact patch (the part of the sensor touching the object)". IDs too: "E-002 (prior ablation)".
- No silent renames: it asks first, then updates the glossary and the log.

## Install

### Claude Code

As a plugin:

```
/plugin marketplace add pratik-ingle/research-companion
/plugin install research-companion@research-companion
```

Or copy the skill in by hand:

```
git clone https://github.com/pratik-ingle/research-companion
mkdir -p ~/.claude/skills
cp -R research-companion/skills/research-companion ~/.claude/skills/
```

### Claude (claude.ai and the desktop app)

1. Zip the skill folder. The zip must contain the `research-companion/` folder itself, not just its contents:
   ```
   cd skills && zip -r research-companion.zip research-companion
   ```
2. In Claude, open Customize > Skills, click +, choose Create skill > Upload a skill, and pick the zip.
3. Skills need code execution switched on in Settings > Capabilities. See [Use skills in Claude](https://support.claude.com/en/articles/12512180) for details, including Team and Enterprise plans.

### Other agents (Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, ...)

```
npx skills add pratik-ingle/research-companion
```

Or copy `skills/research-companion/` into the folder your agent reads skills from.

## Use it

In Claude Code, type `/research-companion`. Anywhere else, ask for it ("use research-companion") or just start talking about your research. For example:

- "I have an idea: ..."
- "Here are the logs from last night's run. What happened?"
- "E-003 finished. Here are the results."
- "Where are we?"
- "What did 'contact patch' mean again?"

## Tips

- Run it inside your project (Claude Code) or connect your project folder, so the log and the glossary carry across chats.
- Commit `research-log/` with your code: your lab notebook gets version history for free.

## License

[MIT](LICENSE)
