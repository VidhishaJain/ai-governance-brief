# AI Governance Brief

A scheduled AI agent that tracks AI policy, regulation and major AI developments around the world, and turns them into a short, one-page brief twice a week.

Built with Claude, without writing a single line of code.

## How it works

The agent runs as a scheduled Claude task every Tuesday and Friday morning. Each run goes end to end with no one watching:

1. **Set the window**: Tuesday's run covers Friday to Monday, Friday's covers Tuesday to Thursday
2. **Search** separately across rules and policy (EU AI Act, India, UK, US, China, Asia-Pacific, OECD, UN, standards bodies), AI incidents, major model releases, safety research and open public consultations, so no area gets crowded out
3. **Check sources**: only official sources and outlets doing their own reporting; every source is opened and its date and details confirmed
4. **Select**: only items that change rules or their enforcement, set a precedent, or carry clear governance consequences
5. **Write** a one-page brief as a new tab in a Google Doc
6. **Log** each item in a running reading log

## What each brief contains

- **The big ones**: at most 3 items, each with what happened and why it matters
- **Also worth knowing**: at most 3 shorter items
- **What's still open**: two questions these events raise
- **Talking point**: one position to argue, and the strongest counter-argument
- **Deadlines**: live consultations and dates in the next 30 days
- **My take**: left empty for my own views

A real brief, exactly as the agent wrote it: [examples/brief-2026-11-13.md](examples/brief-2026-11-13.md). The last item under "What's still open" in that brief became [a post on my blog](https://vidhishajain.github.io/2026/11/who-pays-when-an-ai-key-is-stolen/).

## Stack

| Part | What it does | How it connects |
|---|---|---|
| Claude scheduled task | Runs the agent twice a week | Built-in |
| Web search | Finds and opens primary sources | Built-in |
| Google Docs | Holds the briefs and the reading log | MCP connector |

MCP (Model Context Protocol) is the standard way an AI agent plugs into apps.

## Design choices

- **Primary sources only.** No aggregators, rewrite sites or syndicated copies. If an item only appears second-hand, the agent finds the original or drops it.
- **Short beats complete.** A quiet week gets a short brief. The agent never pads.
- **No invented content.** Every link, date and figure comes from a source the agent opened.
- **The thinking stays human.** The agent gathers and summarises; the "My take" section is mine to write.
- **Narrow permissions.** It only adds to its own document. It never sends email, contacts anyone or edits existing content.
- **It checks its own work.** After writing, it reads the document back to confirm formatting, links and log entries.

## About the prompt

The agent's full instructions are kept private. This repo documents the design and how it runs.

## Status

Built in October 2026.

## Author

Vidhisha Jain · [LinkedIn](https://www.linkedin.com/in/vidhishajain1805)
