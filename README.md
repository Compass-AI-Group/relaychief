# Relay Chief

Relay Chief lets you talk to your AI chief of staff by voice.

## No magic, just the right parts in the right order

Claude voice mode is the star. It hears you and turns your words into text. Relay
Chief passes that text to an agent on your computer and reads the answer back out
loud. Each part is small and does one job.

## The chain

1. You. You speak out loud.
2. Claude voice mode. It hears you and passes your words on as text.
3. Chief of staff. One agent that holds your standing instructions, hands work out,
   and answers in one to three spoken sentences.
4. Orchestrator. It takes a piece of work and runs it through Foreman.
5. Foreman. It gives tasks to workers and tracks review.
6. Workers. They do the work, each in its own session.

You talk only to the chief of staff. The rest runs behind it.

## What you need

- A paid Claude plan.
- The Claude desktop app.
- Claude Code.

## Relay Chief is not a way around Claude Code

Relay Chief follows Claude Code's own security standards and does not change or weaken
them. It adds no override of its own for pushing code, deleting things or sending
messages. Those follow Claude Code's own approval behavior.

Relay Chief offers two ways for Claude Code to ask for permission:

- The allow list, which is already selected. Routine actions run without a question.
  Claude Code asks before anything else, including a push, a delete and a message to a
  real person.
- Bypass. This is Claude Code's own mode, and you choose it. Relay Chief never turns it
  on for you. In bypass, Claude Code does not ask before most actions, so a push, a
  delete or a message to a real person runs without a question.

## Known issue: local checker with a small window

If you point Claude Code's auto mode checker at a local model with a small context window, the checker prompt can grow past that window. Every check is then refused with a context-length error, and Claude Code does not compact the session or show a message (seen in the session, not in logs). The reporter saw the same command refused again and again and calls it a loop. Relay Chief does not change this behavior. A likely workaround, not yet tested, is to set the auto-compact point well under the checker model's window.

Issue: https://github.com/Compass-AI-Group/relaychief/issues/4

## Lessons learned with voice mode

- A chat that starts in voice does not load the connector tools. Type one short message
  first, then switch to voice.
- Voice text can merge with typing in the same terminal pane. Do not type while you
  speak.
- Answers must be short and written to be heard: one to three spoken sentences.
- Keep hard actions at the keyboard. Before a message to a real person, a delete, a
  purchase or an infrastructure change, ask the chief to read it back, and approve it by
  typing. This is a habit we recommend, not a lock Relay Chief adds. Whether Claude
  Code stops to ask depends on the permission choice above.
- Use one pinned chat and reuse it.
