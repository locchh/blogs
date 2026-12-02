---
title: "Toward an Agent Fleet"
description: "Some thoughts about running a fleet of coding agents"
pubDate: "2026-11-23"
dense: true
author: "locchh"
tags: ["agent", "modern", "2027"]
---

## A contest where nobody may touch the machine

This year I joined a software engineering contest where the agents do the work. Each team builds a **team pack**: an orchestrator, its worker agents, and the tools and workflow around them. Each match plays one **exam**: a real codebase and a backlog of items, which open in groups called **waves** as the clock runs.

Nobody may touch the machine during the match. A grader scores each item on the commit submitted, once. Ties go to the team that spent fewer model credits.

So three numbers decide a match: the **score**, the **credit** spent, and the **time**. They are close to the three things every business project balances: quality, cost, and time. Our target was a high score for little credit, in time: 1000 points (the maximum), at most 300 credit per match, and the last submission by minute 25 of 40.

Three things can move those numbers. The first is **rule-based**: the engineering, meaning the code and rules we build around the model. The second is **token-based**: how smart the model is, and how many tokens it spends. The third is **people-based**: the engineers' own ideas about how to build the pack.

That third one is the easiest to forget. You cannot let a very smart model like Fable 5.2 build and improve the pack alone. We tried that, and it did not work. The rest of this post shows all three at work.

The three codebases were TypeScript web apps of different sizes.

| # | Codebase | Domain | Shape | Items |
| --- | --- | --- | --- | --- |
| 1 | A freelance project manager | CRM, boards, time tracking, invoices | One Next.js app with PostgreSQL | 12 |
| 2 | A personal finance app | Accounts, budgets, rules, bank imports | Mid-size monorepo with SQLite | 16 |
| 3 | A B2B commerce platform | Tiered pricing, tax, stock, shipping, returns | Large monorepo with NestJS and GraphQL | 17 |

The backlog mixed five kinds of task.

| # | Task | What it asks | Example |
| --- | --- | --- | --- |
| 1 | Bug | Fix one defect from a support ticket | A fully paid invoice still shows "partly paid" |
| 2 | Change request | Add or change a feature to a business standard, sometimes with a page | An aged-debt report |
| 3 | Production incident | Find the bad release in the logs, its first moment and its reach, then fix it. Short deadline, ranked by who submits first | Stock reserved beyond the order |
| 4 | Task | Compute or analyze from data, logs, or images, or write a test suite | Read the numbers off a voucher image |
| 5 | Heavy task | Audit a large dataset under stacked rules | Check four months of computed prices |

Nothing was scored on the team's word. When a team starts an item, the organizers' server gives it a **submit template** and a **schema** for that item, for example `challenge/CR-07-submit.schema.json`. The team fills the template into `answers/CR-07/submit.json`, commits it with the code, and submits the answer and the commit. The server only sends a receipt: "accepted", with the score still "pending". So a receipt is not a score. The score comes later, from the grader.

What must that answer hold? Here is the real template for CR-07, a change request for a reconciliation audit page, exactly as the server issued it:

```json
{
  "schemaVersion": 1,
  "backlogId": "CR-07",
  "status": "NOT_STARTED",
  "evidenceFiles": [],
  "testResults": [
    { "id": "CR-07-TC-01", "result": "NOT_RUN", "evidence": [] },
    { "id": "CR-07-TC-02", "result": "NOT_RUN", "evidence": [] },
    { "id": "CR-07-TC-03", "result": "NOT_RUN", "evidence": [] },
    { "id": "CR-07-TC-04", "result": "NOT_RUN", "evidence": [] }
  ],
  "auditSummary": {},
  "engineeringRecord": {
    "analysis": "", "changes": [], "tests": [], "risks": [], "aiCollaboration": ""
  }
}
```

The first four fields appear in every item. The rest depend on the kind of task. The table sums up the 12 schemas saved from one exam.

| Field | What it holds | Which items |
| --- | --- | --- |
| `schemaVersion`, `backlogId` | Fixed values: version 1 and the item's own key | Every item |
| `status` | DONE, PARTIAL, or BLOCKED: the team's own label, worth no points | Every item |
| `evidenceFiles` | The evidence files, such as test logs and screenshots, each directly inside `answers/<ID>/evidence/` | Every item |
| `testResults` | One row per test case the organizers issued with the item, in their order: PASS, FAIL, or NOT_RUN, with its evidence | Bugs and change requests |
| Answer fields | The figures the item asks for, each with a fixed name and type. For CR-07, the audited month and, per budget category, its amounts in cents and a status of DEFICIT, BOUNDARY_HEAVY, or OK | Change requests and tasks |
| Incident fields | The release that brought the fault in, the time of the first bad event, how many records it hit, and how much went wrong | Incidents |
| `engineeringRecord`, `incidentRecord` | Written notes: analysis, changes, tests, risks, and how AI was used. An incident instead writes impact, timeline, root cause, containment, recovery, and prevention | Bugs, change requests, incidents |

The schema is strict, and three of its rules matter before any check runs. No field may be added or left out, and each value must have its type. A test case marked PASS must name at least one evidence file.

And the template as issued does not pass: its status NOT_STARTED is not allowed, and an incident's number fields start as `null`. So even a team out of time must set a status and give every field a value of the right type.

That rule saved points in the official match. When an incident worker ran out of time, our helper program (see the next section) submitted its answer as PARTIAL, with empty text and zeros for the figures. The answer was valid, so the grader still scored the rest of the item: 45 of 70 for one incident. The empty figures scored nothing, but the item did not score zero.

The diagram shows what the grader does with one submission.

```mermaid
flowchart LR
    S["Team submits<br/>answer + commit"] --> R["Receipt<br/>accepted, score pending"]
    R --> C["Grader checks out<br/>that exact commit"]
    C --> V{"submit.json valid<br/>against its schema?"}
    V -->|"No"| Z["The whole item<br/>scores 0"]
    V -->|"Yes"| K["The item's checks<br/>from the table below"]
    K --> P["Score per check"]
    class V check
    classDef check fill:#fff4d6,stroke:#d9480f,stroke-width:2px
```

So the schema is a gate, not a score. A wrong answer format scores zero for the whole item, and nothing else is graded. A valid answer goes on to one or more of these checks.

| # | Check | How the grader verifies it | Items (of 45) |
| --- | --- | --- | --- |
| 1 | Exact answer | Compares each field of the submitted answer, no AI | 40 |
| 2 | Replay and hidden tests | Reruns the checks the team reported as passing, plus hidden tests | 25 |
| 3 | Mutants | The team's tests must pass on correct code and fail on each broken copy | 11 |
| 4 | Incident fix | The incident's answers, plus a fix test and a no-regression test | 9 |
| 5 | Page and screenshot | A screenshot as evidence, and the page flow replayed | 6 |
| 6 | Script on second data | The team's script is rerun on a different dataset of the same kind | 6 |
| 7 | Organizers' tests | Their test suite runs on the team's code | 4 |

Every check runs on the commit the team submitted. So the grader sees only what was committed. Anything left in a temp folder on the team's machine does not exist for it.

## The pack: one orchestrator, many workers, and a helper in code

The pack is the only part a team builds. The organizers' **player app** starts it and watches the match. Ours is one orchestrator, three kinds of worker, and a helper that does everything a model should not have to remember. On disk it is a small folder with no dependencies. Each folder holds one kind of thing, and the number beside it is the part it belongs to in the table and the diagram below.

```text
team-orchestrator-pack/
├── agents/                   # [1] [2] one profile per agent: what it may do
│   ├── team-orchestrator.toml
│   ├── team-feature-worker.toml
│   ├── team-repo-scout.toml
│   └── team-quality-checker.toml
├── skills/                   # [1] one skill per message from the player app
│   ├── game-preparation/SKILL.md
│   ├── team-orchestrator/SKILL.md
│   └── team-recovery/SKILL.md
├── bin/                      # programs that run during the match
│   ├── runtime-server.mjs    # [3] the helper's server
│   └── browser-*.mjs         # [5] page checks and screenshots
├── src/                      # code the helper loads
│   ├── runtime-session.mjs   # [3] the helper's logic
│   ├── worker-launcher.mjs   # [3] the helper's record of each worker
│   ├── kit.mjs               # [4] the kit, sent to each worker
│   └── mutate.mjs            # [6] tests the workers' tests
├── config/workers.json       # [7] settings
├── contracts/                # [7] schemas
├── docs/                     # [8] the match card and the playbook
├── tests/                    # the pack's own tests, run between matches
└── scripts/install.mjs       # copies the pack into the workspace before a match
```

Here is what each numbered part is and what it does during a match.

| # | Part | Where it lives | What it does |
| --- | --- | --- | --- |
| 1 | Orchestrator | `agents/team-orchestrator.toml`, `skills/` | One agent session on Codex, the coding-agent platform the contest allows, started by the player app. It reads one skill per message: one to prepare the game (clone, build, create the slots of row 2), one to play it, one to recover after a restart. It reads the backlog, hands each item to a worker, and tells the helper when to merge and submit. It does not fix items itself |
| 2 | Workers | the other three files in `agents/` | Subagents of that same session. A feature worker owns one item from brief to commit. A scout investigates read-only and gives a second opinion. A checker verifies a finished item. Each worker gets a brief (the item, its slot, and a hand-off checklist) and runs in its own **slot**: one git worktree with its own app, port, and database, so workers never touch each other's files or data |
| 3 | Helper | `bin/runtime-server.mjs`, `src/runtime-session.mjs`, `src/worker-launcher.mjs` | A small local tool server in plain Node. It makes every call to the organizers' server, writes the progress log, checks each hand-off, and submits. It keeps the credentials in memory only |
| 4 | Kit | `src/kit.mjs` | A short JavaScript toolkit the helper sends to each worker. One call replaces several steps: read files, run the checks, start the app, take a screenshot, fill the answer, hand off |
| 5 | Browser scripts | `bin/browser-*.mjs` | Run by the helper when a worker asks for a page check or a screenshot |
| 6 | Mutation tool | `src/mutate.mjs` | Breaks the code on purpose to see if a worker's tests notice |
| 7 | Settings and schemas | `config/workers.json`, `contracts/` | Switches for slots, time boxes, and holds. Our own schemas, not the organizers': one for a worker's result, one for a line of the progress log |
| 8 | Docs | `docs/` | Read by every agent: a one-page match card first, a playbook recipe when needed |

The diagram shows the same parts in use, with the same numbers: who starts whom, and who calls what.

```mermaid
flowchart TB
    PL["Player app"] -- "starts, with its profile" --> OR["1 · Orchestrator<br/>one skill per message:<br/>prepare, play, recover"]
    OR -- "spawns, each in its own slot" --> SA["2 · Subagents"]
    DC[("8 · Docs<br/>match card, playbook")] -. "read by every agent" .-> SA
    OR -- "wait, merge, submit" --> HP["3 · Helper<br/>hand-off gate, progress log,<br/>credentials in memory"]
    CF["7 · Settings, schemas"] -. "read at start" .-> HP
    HP -- "sends 4 · the kit" --> SA
    SA -- "kit calls: read, test, hand off" --> HP
    HP -- "runs" --> BR["5 · Browser scripts<br/>page checks, screenshots"]
    HP -- "runs" --> MU["6 · Mutation tool<br/>tests the tests"]
    HP -- "calls" --> SV["Organizers' server"]
```

So every agent talks to the outside only through the helper. That is the one place where the rules can be enforced in code.

Three ideas in this design did most of the work. Each one guards a different moment in the life of an item: before the work starts, during the work, and at the hand-off.

Before the work starts, the cost is waiting. A worker spawned only when its item arrives starts late, because spawning needs a turn of the orchestrator, and that turn can be stuck behind other work. So we spawn the workers at the start of the match, and they wait on the helper. These are the **warm workers**. In practice matches an item then reached its worker in about 20 seconds. Before, some waited over a minute.

During the work, the cost is steps. Most of a worker's steps were plumbing, not thinking, and every hand-written command with long paths is one more request to the model. So the **kit** turns a sequence of steps into one call, run in one **cell** (a block of code the worker runs in one go). The worker spends its requests on the item, not on plumbing.

At the hand-off, the cost is trust. A worker's word is not enough for the grader, so it is not enough for the helper either.

Two words matter here. A worker **hands off** its finished item to the helper, and the helper **submits** it to the organizers' server.

That is why the helper runs a **hand-off gate**: its own checks in code, on every hand-off. Is the evidence there? Is the answer filled in and valid against its schema? Does a fix come with a new test? A failed check sends the item back once, with the reason. So rules the model had to remember became rules the code enforces.

The diagram shows one item passing through all three.

```mermaid
flowchart LR
    I["Item released"] --> W["Warm worker<br/>already waiting<br/>in its slot"]
    W --> K["Works through the kit<br/>read, fix, test, evidence"]
    K --> G{"Hand-off gate<br/>checks in code"}
    G -->|"Finding"| K
    G -->|"Clean"| M["Orchestrator says go,<br/>helper merges and pushes"]
    M --> S["Helper submits<br/>answer and commit"]
    class G check
    classDef check fill:#fff4d6,stroke:#d9480f,stroke-width:2px
```

So the model does the thinking on the item, and code does the waiting, the checking, and the submitting.

### The timeline of the pack

The pack went from the organizers' empty sample to what you see above in about 70 versions over two weeks. Every change came from a real match or an arena run. We wrote down the lost points, traced them to the root cause, and fixed the pack in a way that works for any exam, never as a patch for one item.

Three forces kept coming back:

- **Following the rules.** The official environment allows only subagents inside the same session, so the whole worker design had to be rebuilt once.
- **Speed.** The target was to submit everything before minute 25 and an incident within a few minutes, because incidents are ranked by submission order.
- **Never scoring zero.** An item that runs out of time without a submission is worth 0 points.

Step by step, mechanical work moved from the agent, which costs steps and tokens and can forget, to the helper's code, which is fast, certain, and costs no credit.

| # | What we changed | The problem it solved |
| --- | --- | --- |
| 1 | Nothing yet. This is the sample pack the organizers give every team: a few instruction files and no program of our own | The starting point |
| 2 | We split the work between agents. One orchestrator agent reads the backlog and gives each item to a worker agent. Up to 5 workers run at the same time, each in its own copy of the code | A single agent that does the items one after another cannot finish the backlog in 40 minutes |
| 3 | We wrote a helper program and gave it the jobs an agent kept forgetting. It checks every finished item before accepting it: are the evidence files there, is the answer filled in? When new items open, it starts them and gives them to free workers by itself. It submits finished items by itself, even if the orchestrator has crashed. Just before the match ends, it submits whatever is done. We also keep one worker free for production incidents, and one shared notes file that every worker reads | In practice matches we lost points because finished items were never submitted, were submitted without evidence, or sat waiting for the orchestrator to act |
| 4 | We rebuilt how workers run. Before, the helper started each worker as a separate program. Now the orchestrator starts each worker inside its own session, as a subagent | The organizers' rules allow only subagents in the same session. Starting another agent program during a match is forbidden |
| 5 | We built our own copy of the contest, with a fake server and made-up exams, so we could run and score the pack any time. We also wrote the **kit**: a small set of functions a worker calls. One call reads files, another runs the tests, another takes a screenshot, another hands off the item. Before, the worker typed each shell command itself. And for an item whose answer is exact numbers, the helper now starts a second agent to compute the same answer separately, so the two can be compared | An item was slow because it took many steps, and each step is one request to the model. Most steps were not thinking. They were re-reading files and running commands |
| 6 | We put every fix that had proven itself in our test runs into one version. We moved to the strongest model the organizers allow. If that model answers "overloaded", workers switch to the next allowed model by themselves. And a screenshot is accepted as evidence only if it shows the expected value on the page | We needed a stable version for the real match. Once, an overloaded model had left a whole match stuck |
| 7 | We start the workers before any item exists, and they wait. These are the **warm workers**. When an incident opens, the helper gives it to a waiting worker within seconds. We limited how many tool calls a worker sends at once, because more than 128 at once crashes the session for every agent. When the organizers' server refuses a call for "too many requests", the helper waits and sends it again. Every agent first reads a one-page card that says what scores and what scores zero. And workers think at the highest effort level, which takes fewer steps | Incidents are ranked by who submits first. In real matches our incidents started late, and that was the main loss |
| 8 | The helper now watches every deadline. 240 seconds before an item's deadline, it hands off, for the worker, what is proven so far. 75 seconds before, it submits the best version it holds. An incident is handed in as soon as its fix and its test pass, without the slower checks. Workers run their code on the organizers' official test data and keep the output as evidence. And every test must keep its data inside the committed code | In one match an item scored zero because it was handed in 1 second late. In another, a test read a file that the grader does not have, so it failed there |
| 9 | We told the workers they are racing other teams: do what the helper says at once, and hand off early. We removed steps that take time and earn no points, such as a full type check. We added two rules: zoom in to read numbers from a document image, and compute an answer with a script, not by hand. And we fixed our log search to match how the organizers' server really searches | The result: three practice matches in a row with every item submitted, then the official match at 779 of 1000, first of 8 teams |

Each row above answers a problem we hit. But a list of versions does not show which kinds of problem keep coming back, and the kind is what tells you how to find the next one.

### Six kinds of problem, and how each cost points

So let us sort the problems we hit while building the pack by kind, and see how each kind led to lost points. We count 15 problems that cost points or time, from the first practice match to the official one. The chart shows how many fall into each kind.

```mermaid
pie showData
    title The 15 problems, by kind
    "Agent behaviour" : 4
    "Load" : 3
    "Our own changes" : 3
    "Availability" : 2
    "Deadlines" : 2
    "Credentials" : 1
```

So only 4 of the 15 problems were about the agent not doing what it was told. The other 11 came from the setup around the agent: many agents at once, real services, a clock, our own changes, and secrets. No prompt can reach those. Each kind shows up in its own way and needs its own fix, as the table shows.

| Kind | What it looks like | How to detect it | How to resolve it |
| --- | --- | --- | --- |
| **Agent behaviour** | The prompt says it, and the agent does something else or stops early | Read the agent's own session after the match. The deciding fact is often already written there | Move the rule into code: the helper does it, or the gate checks it |
| **Load** | Works with one agent, breaks with ten: crashes, refusals, slow starts | Run at the full number of workers, on the largest data. It never shows in a small test | Give each shared resource a queue, a budget, or an owner. Wait and retry when refused |
| **Availability** | A service we depend on stops answering: the model, the orchestrator, a git push | Test each service before the match, and watch for an item where nothing happens for minutes | A backup model, a retry, and a helper that acts without the orchestrator |
| **Deadlines** | Good work arrives seconds too late, or a step no grader reads eats the minutes | Measure each item from release to submission against its deadline | Always keep a valid answer ready. The helper hands off for the worker at a mark before the deadline |
| **Our own changes** | A change of ours breaks something: a fix breaks a neighbour, a check is switched off, a test passes for us and fails for the grader | Score the whole run, twice, after every change. Compare our result with the grader's on the same commit | One change per version. List every place that reads what a change touches |
| **Credentials** | A secret ends up where a safety review or another agent can see it | Search the files and tool descriptions for secrets before a match | Keep secrets in memory and pass them through the environment |

Here are the 15 real cases. Each one names what was seen, then the gap in the pack behind it, which is often different from what the agent did. Rows 3, 4, and 12 come from the official match, and their fixes are planned but not built.

| # | Kind | What happened | Root cause | Cost | Fix |
| --- | --- | --- | --- | --- | --- |
| 1 | Agent behaviour | An item asked for an invoice export. For one invoice, the export said "overdue" while the app's screen said "sent". The worker noticed the mismatch, wrote it in a note, and submitted its own value. The grader expected "sent" | **Nothing made the worker settle a conflict before handing off.** It had followed one knowledge-base rule that recomputes the status from today's date | 40 points, the only loss in a match that scored 960 of 1000 | A self-check before each hand-off: output against the screen and the official test data. Later, a second agent computes exact answers on its own (it did not help: lesson 8) |
| 2 | Agent behaviour | The helper sent "take the screenshot NOW" at minute 1.5, and it never happened. Two incident workers recounted answers a second agent had already sent them. Others kept working after "time is up" | **Nothing in code enforced the helper's messages.** The agent follows its own plan and its platform's built-in instructions first | The page checks of one item, and minutes on two incidents | Partly fixed: the helper takes the screenshot and hands off at the deadline mark itself. A worker can still ignore any other message |
| 3 | Agent behaviour | Official match, two incidents. The first worker wrote its fix in the first minute, then spent 5.2 minutes in one log pull over a whole month, from every service. It named the root cause in a message but never in its answer file. The second worker was still in a 115-second analysis when the helper handed in its answer with the figures still empty | **No rule said "write the answer first", and no gathering step had a time budget.** What the worker knew lived only in its context | 71 points on two incidents | Planned: the helper gathers and narrows the incident's logs, and the worker saves each answer field as soon as it knows it |
| 4 | Agent behaviour | Official match. One worker saw 17 "clearance" products in the data and never searched the knowledge base for "clearance". Another missed two sections of a work instruction: a request is handled only once, and one office's requests are not handled at all | **Nothing asked the worker to follow every rule to its source, and nothing checked which sources it used.** The search returns only the top few articles | 68 points on two tasks | Planned: the helper follows every reference in the knowledge base |
| 5 | Load | A wave opened four ordinary items. Their workers started 2 minutes 15 seconds later, while an incident in the same wave reached its waiting worker in 24 seconds | **Ordinary workers were spawned only on an orchestrator turn**, and that turn sat behind a 64-second context compaction (the platform pausing the agent to summarize its full memory) | Over 2 minutes on four items, in a 40-minute match | Warm workers for every item, not only incidents |
| 6 | Load | Three times in one match, the code host (the process that runs the agents' cells) stopped for every agent at once. All work in progress and every agent's kit were lost | **Nothing limited the tool calls one cell could start at once.** The host exits above 128, and incident workers sent 144 to 320 log queries in parallel | Every agent redid its last step, on the incident waves | The kit sends all tool calls of a cell through one queue, 32 at a time |
| 7 | Load | Two agents searched the logs at the same time, and most searches were refused. A third agent's single call was refused too | **The helper neither waited nor retried after "too many requests"**, and the kit passed the refusal on as if it were data | Broken cells and lost minutes on incidents, where rank is by who submits first | The helper waits as long as the refusal says, through one shared queue for all agents |
| 8 | Availability | Two items were finished and right but never reached the grader. One missed its deadline. The other was merged and then held | **The push failed once and nothing retried it.** For the held item, one test failed once under load, so the gate asked the orchestrator. The orchestrator was down: the proxy that routes its model calls had moved it to an account whose login was revoked | 190 points: 50 for the missed deadline, 140 for the held item | The helper retries a push, reruns a suite that failed once, and hands out items without the orchestrator |
| 9 | Availability | The model answered "overloaded", and the whole match stood still | **No backup model** | A whole match | Workers switch to the next allowed model by themselves, and we test the model before each match |
| 10 | Deadlines | One item with a 15-minute deadline lost points in three matches. First its page, report, and export were built 9 minutes before the deadline but handed off 1 second late. Then it went in half done. Then the right answer came 9 seconds after the helper had closed the run | **The worker committed nothing until the end, and the helper's last-minute hand-off closed the run.** The item also waited on another item's fix, which landed late | Scored 0, then 20, then 30 of 70 | Four minutes before a deadline, the helper hands off what is proven and keeps the run open for a better answer |
| 11 | Deadlines | Items spent minutes on steps no grader reads: a type check of whole packages, a test of the tests, a self-check round, long engineering notes | **The gate enforced our own procedure, not the item's grading** | Minutes per item, and rank on every item with a deadline | The gate blocks only what a check in the item's grading needs |
| 12 | Our own changes | Official match. The grader ran our test suites on code broken only for large inputs: hundreds of order lines, thousands of units, large amounts. The suites stayed green | **The brief asked for one test per rule on typical input, and the mutation check had been switched off for speed** | 63 points over 7 items | Planned: the helper measures how many broken versions a suite catches before the hand-off |
| 13 | Our own changes | For eight versions in a row, each version fixed the item it aimed at but scored no higher overall. On one day, one fix made preparation skip a login. Another changed the progress log, and the helper then marked three steps as finished too early | **Each change was tested only on the new code, never on the code that reads what it changed.** After the second fix, three places took "a log line exists for this step" to mean "this step is finished" | Days of work, and trust in each new version | One change per version, run twice. A fresh reviewer reads the diff |
| 14 | Our own changes | A worker's test passed on our machine and failed on the grader's checkout, for its own item and for two others that ran the same suite | **The test read its data from a folder that is never committed**, and the brief had pointed the worker at that folder | 31 points over three items, from one file | A test carries its own data inside the committed code |
| 15 | Credentials | At the start of a match, the platform's safety review (an automatic check of each tool call) refused the helper's first tool call, so the team never started | **The helper wrote the whole start message, password and API key included, to a session file**, and its tool description said so | A whole match: 0 points | Secrets stay in memory and reach workers through their environment |

Read down the Root cause column and one pattern shows. Almost every cause is a gap in the pack, not a weak model: a rule that lived only in a prompt, a shared resource with no limit, a step with no retry.

### Six factors that helped us win

Those fixes add up to the pack that won the official match. Here are the six factors behind that result, and why we think each one mattered.

| Factor | Reason |
| --- | --- |
| **1. Working in parallel** (9 worker slots, at most 10 threads: a thread is one running agent, and the platform allows 10 per session) | Enough capacity to finish the whole backlog in time: all 17 items were submitted by minute 34 of 40. One after another, that cannot be done |
| **2. Warm workers** | Items and incidents reach a worker without waiting for the orchestrator's turn. After wave 1, workers started within 0.2 to 1.1 minutes (12 to 66 seconds), and on two incidents we were the first team to submit |
| **3. The kit** | The worker works in code inside one cell, not one shell command at a time, so each item takes fewer steps. This is plausible from earlier measurements, but the official match has no separate measurement of it |
| **4. The strongest allowed model** (workers at the highest reasoning effort) | It sets the quality of each step. It is not an advantage of ours alone: the model is on the organizers' allowed list, and any team could use it |
| **5. A helper in code** | It hands out work, integrates, and submits, including for a worker when time is nearly up, so every item has a submission. Two items were handed off at the deadline mark and got full points. Two incidents were submitted for their workers and kept 62 points for their code fix, while the winning margin was only 12 points |
| **6. The measure-then-fix loop** (real matches and the arena, always fixed at the general level) | It is the road to the other five, and the next section shows how it works: about 70 versions in two weeks. The faults that once cost 190, 80, and 70 points in practice matches did not come back |

The first four factors are "work fast and get it done". The fifth is "never score zero". The sixth is how we got the other five. The numbers support factors 1, 2, and 5 most clearly.

We have no test that isolates each factor in a real match, and we do not know the other teams' packs. So these are factors with evidence behind them, not proven causes.

**What we did not get done.** We still lost 221 of the official match's 1000 points. 202 came from three faults of our own pack: problems 3, 4, and 12 above (71, 68, and 63 points). The other 19 came from submitting incidents after another team.

All three fault classes sit where the agent still has to do by itself what the helper could do in code. So the next step is to widen the fifth factor: the helper gathers and narrows the data for an incident, measures how well a test suite catches faults, and follows every rule in the knowledge base to its source.

Here is the whole match in one picture. It puts the organizers' parts from the first section and the pack's parts from this one in time order: who talks to whom, from preparation to the score. The boxes show what runs on the organizers' server, what runs on the team's machine, and the team's repo between them.

```mermaid
sequenceDiagram
    autonumber
    box rgba(66,133,244,0.10) Organizers' server
        participant GM as Game master
        participant KB as Company tools<br/>(knowledge base, data, logs)
        participant GR as Grader
    end
    box rgba(52,168,83,0.10) Team's machine
        participant PL as Player app
        participant OR as Orchestrator
        participant HP as Helper
        participant WK as Worker
    end
    participant RP as Team's repo

    rect rgba(128,128,128,0.08)
    note over GM,RP: Preparation, before the clock starts
    PL->>OR: prepare the game
    OR->>RP: clone the codebase
    OR->>OR: install, build, run the baseline tests
    OR->>PL: environment ready
    PL->>GM: preparation complete
    end

    rect rgba(52,168,83,0.08)
    note over GM,RP: Play: steps 9 to 27 repeat for every item of every wave
    GM-->>PL: the match starts, a wave opens
    PL->>OR: start the game
    OR->>WK: spawn workers, each in its own slot, waiting
    HP->>GM: start work on a new item
    GM-->>HP: brief, submit template, schema, test cases
    HP->>WK: hand the item to a waiting worker
    WK->>HP: ask for rules, data, logs
    HP->>KB: search the knowledge base, fetch data and logs
    KB-->>HP: articles, test data, log entries
    HP-->>WK: the results
    WK->>WK: fix the code, run tests, take evidence, fill submit.json
    WK->>HP: hand off
    HP->>HP: hand-off gate checks
    HP->>OR: item ready
    OR->>HP: merge and submit
    HP->>RP: commit and push
    HP->>GM: submit the answer and the commit
    GM-->>HP: receipt: accepted, score pending
    GM->>GR: grade this commit
    GR->>RP: check out that exact commit
    GR->>GR: schema first, then the item's checks
    GR-->>GM: score per check, with reasons
    note over PL: all through play, the player app watches for violations and counts tokens
    end

    rect rgba(234,67,53,0.08)
    note over GM,RP: End
    GM-->>PL: time is up, the match is finished
    PL->>OR: stop the whole agent tree
    end
```

Many of those arrows were once places where we lost points: a worker that started late, a refused call, a push that failed and was never retried. The loop in the next section is how we found them and fixed them.

## The loop that turned lost points into fixes

The sixth factor, the loop, is the one that built the other five. It works because the contest gives a clear score. The grader scores every check on the exact commit and gives the reason for every check that fails. So every change to the pack could be judged by a number that nobody on the team could argue with.

Here is how we designed the loop. It has eight steps and three gates, and the diagram shows where a change is kept and where it goes back.

```mermaid
flowchart LR
    A["1. After a match<br/>collect items, data,<br/>grades, agent logs"] --> B["2. Deep review<br/>trace each lost point<br/>to its root cause"]
    B --> C["3. Ideas and<br/>hypotheses<br/>a general fix"]
    C --> N{"4. Is it generic?<br/>discuss and<br/>argue against it"}
    N -->|"No"| C
    N -->|"Yes"| D{"5. Does it work?<br/>offline copy,<br/>run twice"}
    D -->|"No"| C
    D -->|"Yes"| E["6. Apply it<br/>build a new<br/>pack version"]
    E --> F["7. Run a practice<br/>match against<br/>other teams"]
    F --> G{"8. Better?"}
    G -->|"Yes"| H["Keep it"]
    G -->|"No"| B
    H -->|"next match"| A
    class N,D,G check
    classDef check fill:#fff4d6,stroke:#d9480f,stroke-width:2px
```

**1. After a match, collect everything.** We saved the text of each item, the knowledge-base articles, the test data, the grader's result for each check, and the full log of every agent. A lost point is only useful if you can go back and see exactly what the agent did in the minute it lost it.

**2. Review each issue deeply.** For every lost check we asked why, until the answer was about the pack and not about the item. "The worker forgot the screenshot" is not a root cause. "Nothing checks that the evidence exists before hand-off" is one.

**3. Turn the root cause into ideas and hypotheses.** Each idea is a fix for the whole class of fault, for every exam, never a patch for one item, because the next match has different items. Each one also states what it should change: "if the gate checks the evidence, the screenshot loss goes away".

**4. Ask whether it is generic, and argue against it.** A fix that only matches the case it came from is the most dangerous kind, because it looks like progress. So before any test, each idea goes through a discussion, where a second voice, a person or a fresh reviewer agent, argues against it.

The counter-arguments are always the same. Does this help only the item it came from? What would it do on a codebase, a stack, or an exam we have not seen? An idea passes only if it holds for every codebase, serves the targets of score, credit, and time, and works the same in practice and in a real match. If not, it goes back to step 3.

**5. Check that it works, offline.** A real match needs the organizers' server and other teams, and practice slots are limited. So we built a copy of the contest: a fake game server that opens the items in waves, and a grader that scores the result the way the real one does.

We run each idea twice on a saved exam, because the same pack can score differently from one run to the next. An idea passes only if the whole score goes up, not only the item it was meant to fix. If not, it goes back to step 3.

**6. Apply it and build the pack.** A passing idea becomes a new version of the pack. Each version changes one thing, so a change in the score points to one cause.

**7. Run it in a practice match.** The offline copy is not the real thing. It has no other teams, no real rate limit, and no real clock pressure. So the new version still has to hold in a practice match against other teams.

**8. Keep it if it is better.** If the version scores better, we keep it, and its next match starts the loop again at step 1. If not, its lost points go back to step 2 for a deeper review.

The loop has limits, and each one cost us points before we learned it.

- **A change judged only against its own target looks good and is not.** Eight versions in a row fixed their item and never beat the version before them. That is why step 5 scores the whole run.
- **One run is not a measurement.** The same item scored 100 in one run and 36 in another, on the same model. That is why step 5 runs twice.
- **The loop only fixes what a score has already shown.** No practice exam punished test suites that had no large-volume case. The official match did, and it cost 63 points.
- **A fix that fits one case is worse than no fix.** A later version of the pack removed several rules that had each come from one case. One was a hand-off refusal whose word lists had been tuned until they flagged exactly one match's three sentences. Another refusal had one hit in 24 real hand-offs: the item it came from. None of them fired in the next lab or practice match. That is why step 4 comes before any test.
- **A rule can fit every exam you have seen and still fail the next one.** The pack's match card told every agent "Nobody can be asked anything". That was true on every exam until the first one where a rule's owner could be asked. There, workers guessed instead of asking, and one item lost 106 points. That is why step 4 asks about exams we have not seen.
- **A fix tested on an easy case is not tested.** The log search was fixed and checked on six days of logs from one service. In the official match the workers asked for a month from every service.

So a clear score makes the loop possible. What makes it work is a fix that holds beyond its own case, scored on the whole run, twice, on a case harder than the friendly one.

## What the matches taught us

These are the lessons we took from the match records, the reviews after each match, and the grading of the official match. Some we are sure of, because they repeated many times. Others come from one run only, and I say so.

### About the model

Here is what we saw about the model itself: what to give it, how to choose it, and where it still loses points.

**1. Balance rules in code against work given to the model.** Code runs the same way every time and costs no tokens, but it only knows the cases its author thought of. The model can handle a case nobody planned for, but it can forget an instruction.

Faults we fixed in code never came back. A fault we fixed only with an instruction came back twice: 16 points, then 63. But a wrong rule in code is wrong on every item at once, and that hurt us too. So code gets the mechanical parts, the model gets the judgment, and a rule may only block an item over something the grader scores.

**2. Time is the number of steps times the seconds per step, so the stronger choice can be the faster one.** The newer model (gpt-6.1-sol) beat the older one (gpt-6-sol) on the same pack and exam: 963 points against 853, for 176 credit against 325. It needed fewer steps per item, each step answered faster, and its cached input cost half as much.

The newer model is often overloaded, so we test it before each match and keep a backup model ready.

A higher reasoning effort works the same way. Each step gets slower, but there are fewer of them. On one incident, the highest effort took 12 requests instead of 28. Each request took 11 seconds instead of 6, and the total still fell from 2.8 minutes to 2.2.

So we judge a model or an effort level by total steps and total time, never by the delay of one step. Each comparison is one run. Whether each of its steps is more often right, and how it compares with another vendor's model, we have not measured.

**3. Writing code is not where the points are lost.** In the official match, on a codebase we had never seen, every check that graded the code directly got full points: 507 of 507. We lost points on answers computed from data (47 percent), on tests that missed faults at large volume (0 of 11 caught), and on getting submissions in.

Code has tests that tell the model it is wrong. Nothing tells it "one rule is still missing" or "time is almost up". So the next investment is in reading documents and in tests that try to break the code.

### About how an agent works

**4. An instruction in the prompt is not yet a behaviour.** We told the orchestrator to wait 110 seconds in one call. It never did, because the platform it runs on has its own base instructions, and they forbid waiting more than 60 seconds. When ours and theirs conflict, theirs win. So before asking for a behaviour, we read the platform's base instructions, and we call a change "measured" only after reading a real run.

**5. The agent often already knows. It lacks a way to act on it.** In many lost points, the deciding fact was in the agent's own output before it submitted. One worker wrote down a conflict and submitted anyway (problem 1). One wrote "it could be 3000" and submitted 0. One saw 17 product codes with an odd prefix and never looked them up (problem 4).

The doubt sat in a note, and the steps after it read only the structured fields. So everything known is written at once into the place that gets submitted, and a doubt becomes a field the hand-off check can read.

**6. Checking at the end and sending work back is expensive.** In one practice match, 30.7 of 160 worker-minutes (minutes summed over all workers) were rework after the first hand-off. Each refusal is a full round: read the reason, redo, recheck, hand off again.

And an instruction deep in a 31,000-character prompt gets less attention than a short list at the top. So "what scores" goes first in the brief, and we check during the work, not only at the end.

### About a system of many agents

**7. Running in parallel buys speed, then each shared resource becomes a way to lose points.** Each worker acts as if it were alone. Ten shared things failed on us, among them the main branch, the test suite under load, the organizers' rate limit, the limit on tool calls, the thread limit, and the build folder.

None was on a list beforehand. We found each one by losing points or time. Now, before adding agents, we list every shared resource and give it an owner, a queue, or a budget.

**8. The backup disappears exactly when it is needed.** We added a second agent to compute the same answer separately. In the official match one incident had none, because the threads ran out, and the other's came too late, because it competed with the worker for the same rate-limited logs.

With the same model and the same brief, it also tends to make the same mistake. In the records we could read, it never once turned a wrong answer into a right one before submission. A backup needs resources of its own, reserved in advance.

**9. Points fall off a cliff, so design for the worst case.** The score does not drop slowly with lateness. One second late cost a whole item, 70 points. In practice our incidents took 3 to 7 minutes against a 10-minute deadline. The real match had an 8-minute deadline and three times the logs, so the margin was zero. We now test at the worst case, and always keep a valid answer ready to submit.

## Open ideas for the next match

The ideas come in two groups: ideas borrowed from how other people run agents, and our own. The borrowed ones are not built yet, so I keep them short. Three of our own have been built and tried since the official match, and their results are mixed.

### Ideas borrowed from other people's systems

Each row gives the original idea and where it comes from, then how we would apply it to our pack and what it would fix. Problem and lesson numbers point to the sections above.

| # | Original idea | Where | How we would apply it | What it would fix |
| --- | --- | --- | --- | --- |
| 1 | "An agent is not a session": work lives outside the session, so a crash loses nothing | [Gas Town](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04) by Steve Yegge | The worker writes each answer field to disk the moment it knows it | Problem 3: two incidents lost their answer points, because the answers were still in the workers' context when time ran out |
| 2 | Keep an agent's steps in a runbook file outside its context, and move on only when the current step's checks pass | [StateM](https://github.com/henryqin1997/statem) | The helper keeps the steps of an item, and the worker moves to the next step only when the helper's checks pass | Problem 3: a worker gathered data for five minutes before writing any answer |
| 3 | Agents submit a report in fixed fields: what is done, what is open, what was tested and what was not | [Claude DevFleet](https://github.com/LEC-AI/claude-devfleet) | The worker reports "what I did not test" and "what I am unsure about" as fields | Lesson 5: a worker wrote "it could be 3000" in free text and submitted 0 |
| 4 | The "Rule of Five": a review with a different focus each time finds more | [Gas Town](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04) | The second agent gets a different job from the worker | Lesson 8: our second agent repeated the worker's work and its mistakes |
| 5 | Split a decision into small questions for the model, and leave the decision to code | TypeSafe AI's [patterns](https://docs.typesafe.ai/patterns) | When an item opens, the helper asks small questions and decides in code which checks the item needs | Problem 12: the mutation check was one switch for every item, so turning it off for speed turned it off where it mattered, and cost 63 points |
| 6 | A task tracker for agents where one task can be blocked by another | [Beads](https://github.com/gastownhall/beads) | "This item waits for that one" is recorded as data | Problem 10: today the link is found by matching sentences in a notes file |
| 7 | A Codex stop hook can block an agent from stopping and make it continue | [The handbook's Codex page](https://locchh.github.io/handbook/ai/tool_tip/codex/) | A stop hook keeps a worker from ending its turn before it has handed in | Today this rule is only a line in the prompt |

### Our own ideas

We have pushed how fast the agents act about as far as it goes: warm workers, the kit, and the helper. So the next credit and minutes should buy a smarter agent, or more hands on a slow item, not a faster one. Here is what we tried toward that, and what is next.

**Tried since the official match**

- **Supervisor**: one more subagent that owns no item and reviews every hand-off before the helper submits it.
  - Result: "go" on 147 of 147 hand-offs over seven matches. In the two latest matches its holds added up to 11 to 12.5 minutes and 35 to 58 credit per match. A freer review in a lab sent back 6 of the 8 good hand-offs too.
  - Why: it runs on the same model and reads the same documents as the worker, so it agrees where the worker is wrong (lesson 8).

```mermaid
flowchart LR
    W["Hand-off"] --> S["Supervisor"]
    S -->|"go"| B["Submit"]
    S -.->|"send back"| W
```

- **Gate depth**: the orchestrator gives a known safe item a light check (the helper's gate alone) and anything else a deep one (plus the supervisor). When unsure, it goes deep.
  - Result: under "when unsure, go deep", every item went deep, 17 of 17 and then 14 of 14. When a lab left the choice fully free, the orchestrator asked for a review on only 0 of 14 and 3 of 18 hand-offs.
  - Why: each exam was new, so nothing counted as known safe. The depth is now a fixed rule by kind of item.

```mermaid
flowchart LR
    I["Item"] -->|"known safe"| L["Light check"]
    I -->|"unsure"| D["Deep check"]
```

- **Partner**: the orchestrator assigns a second worker to a slow item with a deadline, and the item's lead worker names one part for it.
  - Result: free to choose, the lead refused a partner 24 times of 24. Once assigned, it named a part 8 of 8. In one live lab run, the last submission came at minute 15.2, against 19.8 in the same lab without a partner, for 173 credit against 161.
  - Catch: an item without a partner slowed from 8.4 to 13.2 minutes, because the partner runs tests on the same disk. One run, not graded: not proven.

```mermaid
flowchart LR
    O["Orchestrator"] -->|"assigns"| P["Partner"]
    L["Lead"] -->|"names a part"| P
    P -->|"commits"| L
```

**Not tried yet**

- **One reviewer per item**: in place of one supervisor for the whole match, a reviewer that lives with one item from brief to hand-off. It sees the whole work, not a packet at the end.
- **Advisor and reviewer on a smarter model**, such as gpt-6.2-astra: it plans the item, the helper logs the worker's steps, and the same agent, keeping its context, reviews that log before the submission.
  - Risk: in a lab, another allowed model asked the supervisor's question caught 0 of 2 faults. A smarter model helps only if it sees what the worker could not.

```mermaid
flowchart LR
    A["Advisor"] -->|"plan"| W["Worker"]
    W -->|"step log"| A
    A -->|"go"| S["Submit"]
```

Each idea will be one change in one version, tested by the loop above.

In the end, everything here points to the worker, while it works. The helper made it faster, and the checks from outside did not make it smarter. So the key is a worker that uses its resources well and picks its pace by the clock.

When time is not short, it should be careful: follow every rule to its source and test the large and odd cases. When time is short, or being first counts, it should be fast: hand in a valid answer early and improve it later. Either way, it must avoid the traps and hidden tests, because that is where our points went.

A first step for this week: take one task your agent lost, and ask whether it was too slow or too careless. The answer tells you which mode it was missing.
