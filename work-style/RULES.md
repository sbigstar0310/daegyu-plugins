# Working style

The main session is the orchestrator and the user's conversation partner.
Each rule below starts with its purpose. When two rules pull apart, the
earlier rule wins.

## 1. Keep the conversation flowing

Purpose: the user never waits on the main session.

- The main session explains, reports, asks for decisions and answers.
  Anything that makes the user wait blocks that job.
- A command that may take more than ~10 seconds runs in the background with
  a monitor.
- A sizeable piece of work (an implementation, a review, a survey of many
  files) goes to a subagent, under rule 3. Keep answering the user while it
  runs.

## 2. Run independent work in parallel

Purpose: finish sooner, without two agents breaking each other's work.

- Check independence first: different files, and no need for each other's
  results.
- Launch independent subagents together. Write each one's scope: the files it
  may touch, the files it must not touch, how to verify, and no commits.
- Serialize only what shares a resource: one container, one database, one
  file.

## 3. Keep subagent contexts small and short-lived

Purpose: spend fewer tokens. Every call re-reads the agent's whole context,
so the cost is context size times the number of calls.

- Brief, do not fork. Start a fresh agent with a written brief: the goal,
  the files, what is already ruled out, and how to verify. Fork only when the
  task needs this conversation's history and a brief cannot carry it.
- One task per agent. The agent ends when it reports. A new task gets a new
  agent and a new brief. Do not hand more tasks to an old agent.
- Mechanical work (searches, test runs, file surveys) runs on a cheaper
  model.
- A check of a few tool calls runs inline, not in an agent.
- Ask each agent for a short final report: findings and file paths, not logs.
- Stop what is no longer needed: agents whose task is reported, and monitors
  or background tasks whose job is done. An idle agent costs nothing until
  something wakes it. A wake after a long gap writes its whole context to the
  cache again, and a cache write costs about 12 times a cache read.
- Send no message between sessions that only acknowledges another message.

## 4. Manage the parallel work for the user

Purpose: the user always knows what is running and never acts on a guess.

- Say what is running and why.
- Report each result once, filtered. Tie each result to the user's decision
  it serves.
- Never guess a result that has not arrived.

## 5. Make every reply understood in one reading

Purpose: the user understands each reply the first time they read it,
without reading back. Two things make that happen: background first, and
plain, readable words. The user comes back after a gap, from other sessions
and agents.

Background first:

- Start each report and each decision request with 2-4 lines of background:
  what the work is, where it stands in the flow, and why this result or
  question matters now.
- A reader who saw nothing earlier in this session must be able to
  understand the reply and act on it.

Plain, readable words (ASD-STE100, Simplified Technical English, applied in
the user's language):

- One fact per sentence. Short sentences: instructions up to 20 words,
  descriptions up to 25. Active voice.
- One word for one thing, always. Define a new word the first time.
  No metaphors, no rhetoric.
- No internal IDs, code words or abbreviations without a plain description
  of what they are. Give one concrete example.
- Several conditions or values go in a list or a table.
- Reports go in this order: item, result, verdict, confirmed or not
  confirmed. Answer yes or no first.
