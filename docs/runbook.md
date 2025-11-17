# Nov Taxman – Runbook: How to Start Agent Sprints

This runbook explains how to use ChatGPT Codex (or similar) with the **agent personas** to deliver tickets with minimal human involvement.

---

## 1. Before You Start

1. **Clone the repo** and ensure you can run:
   - `cd backend && npm install`
   - `cd frontend && npm install`
2. Verify basic scripts:
   - Backend: `npm run dev`, `npm test`
   - Frontend: `npm run dev`, `npm test`
3. Open the monorepo in **VS Code**.

Ensure the following docs exist and are reasonably up to date:

- `docs/vision.md`
- `docs/architecture.md`
- `docs/backlog.md`
- `docs/coding-standards.md`
- `docs/test-strategy.md`
- `docs/agent-protocol.md`
- `docs/runbook.md` (this file)

---

## 2. Persona Prompts (Quick Reference)

You don’t need to memorize these; you can keep them in a snippet manager.

### 2.1 Orchestrator Agent Prompt

Use this when you want to run an **autonomous sprint** (e.g. 3 tickets):

> You are the ORCHESTRATOR AGENT for the Nov Taxman project.  
> Your job is to run an autonomous mini-sprint using the PM, Architect, Engineer, and Tester personas defined in `docs/agent-protocol.md`.  
>  
> Context (paste):  
> - `docs/vision.md`  
> - `docs/architecture.md`  
> - `docs/backlog.md` (latest)  
> - `docs/coding-standards.md`  
> - `docs/test-strategy.md`  
> - `docs/agent-protocol.md`  
>  
> Tasks:  
> 1. Read and respect the agent protocol.  
> 2. Select the next 3 tickets from `backlog.md` whose status is `[ ]`, in milestone order.  
> 3. For each selected ticket, sequentially:  
>    a. Summarise the ticket.  
>    b. Activate ARCHITECT persona to propose a short plan (only if needed).  
>    c. Activate ENGINEER persona to implement the ticket, outputting code blocks for all changed files.  
>    d. Activate TESTER persona to add/adjust tests, outputting test file changes.  
>    e. Propose an updated `backlog.md` with that ticket marked `[x]` if the work appears complete.  
> 4. After all 3 tickets, output:  
>    - An updated `backlog.md` section with new statuses.  
>    - A short sprint summary listing tickets completed and tests added.  
>    - A list of commands I should run locally to validate the sprint (e.g. backend/frontend tests).  
>  
> Rules:  
> - Do not change `agent-protocol.md`.  
> - Do not invent new tickets or scope.  
> - Do not modify unrelated files.  
> - If unsure about a change, leave a note instead of guessing.  
> - Stop after 3 tickets and wait for my confirmation to continue.

You then paste the updated `backlog.md` back into your local file, run tests, and commit.

### 2.2 PM Agent Prompt (Optional)

Use when you just want to adjust backlog/priorities:

> You are the PM Agent for Nov Taxman.  
> Here is the current `backlog.md` (paste).  
>  
> Tasks:  
> 1. Mark tickets as `[x]` if they are clearly completed (I will tell you which ones if needed).  
> 2. Reorder tickets within each milestone to reflect a logical implementation order (walking skeleton first).  
> 3. Suggest any missing technical tickets (tests, refactors) but put them in a separate section titled “Proposed (not approved)”.  
> 4. Output only the updated `backlog.md` content.

---

## 3. Running a Sprint (Hands-Off Mode)

### Step 1 – Create a Git Branch

From repo root:

```bash
git checkout -b sprint/N
```

Where `N` is the sprint number or date.

### Step 2 – Open Codex in VS Code

1. Open a new chat.
2. Paste the **Orchestrator Agent Prompt**.
3. Paste the contents of the docs listed in the prompt (or a condensed version if context limits require it).
4. Hit run.

### Step 3 – Let It Work

- The Orchestrator Agent will:
  - Choose 3 tickets.
  - Call internal personas.
  - Output code blocks for each file change.
  - Propose an updated `backlog.md`.

### Step 4 – Apply Changes Locally

You:

1. Copy each code block into the corresponding file in your repo.
2. Replace `backlog.md` with the updated version the agent produced.
3. Save all files.

### Step 5 – Run Tests

In separate terminals:

```bash
cd backend
npm test

cd frontend
npm test
```

If e2e tests exist:

```bash
cd frontend
npm run test:e2e
```

Fix issues by:
- Pasting error messages back into Codex and asking the Engineer/Tester persona to correct them.
- Re-running tests until clean.

### Step 6 – Commit & Push

```bash
git status
git add .
git commit -m "sprint: complete tickets X, Y, Z"
git push origin sprint/N
```

Then open a PR if using GitHub.

---

## 4. Chaining Sprints (Semi-Autonomous Mode)

If you want to run multiple sprints back-to-back with **minimal oversight**:

1. After the first sprint, run tests.
2. If things are stable, you can instruct:

> Orchestrator Agent:  
> Continue with the next 3 tickets following the same rules.  
> Stop after completing at most 3 more tickets and await confirmation.

This keeps risk bounded while still reducing your involvement.

---

## 5. Recovery & Resets

If the agent output becomes confused or inconsistent:

1. Reset the chat.
2. Use the Orchestrator prompt again with:
   - The latest `backlog.md`
   - The latest `architecture.md`
3. Optionally, restrict it:

> For this sprint, only work on tickets: [list IDs]. Ignore all other tickets.

---

## 6. Human Oversight Checklist

After each sprint, quickly check:

- [ ] Tests pass.
- [ ] No unexpected new dependencies.
- [ ] No large, unexplained file deletions or renames.
- [ ] Reports (BAS/P&L) still produce sensible numbers with sample data.

If all good → merge and move on.

---

## 7. Future Enhancements

Later, the runbook can be extended to include:

- Hooks/scripts that automatically:
  - Apply diffs.
  - Run tests.
  - Generate a summary report.
- Additional personas (e.g. “Refactor Agent”) with stricter rules.

For now, this runbook supports a **safe, semi-autonomous workflow** where you can kick off a sprint, let agents work for a while, and come back to review + merge.
