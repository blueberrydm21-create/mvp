# MVP: Two-Agent Coding Workspace

## Vision

Build a coding workspace where a person can work with two independent AI
coding assistants at the same time and let those assistants communicate
directly. The first intended pairing is Copilot and Kilo.

Today, putting two assistants side by side does not give them a shared view of
the other conversation. The workspace should remove the need for the user to
manually relay every question, answer, and result.

## MVP experience

- Show one conversation pane for each assistant.
- Give both assistants a shared, visible way to exchange messages and hand off
  work, with the user able to follow the conversation.
- Let both assistants work from the same selected project or repository
  context.
- Embed one joint CLI/terminal between the two conversations. Show commands and
  their output in a shared stream so both assistants can use the same results.
- Require the user's approval before a proposed command runs. Make it clear
  which assistant proposed it, and provide controls to pause or stop a running
  command.
- Make changes and handoffs visible so the assistants do not silently overwrite
  each other's work.

## Intended workflow

1. The user selects a project and gives the assistants a coding task.
2. Either assistant can ask the other for input or pass along a focused handoff.
3. An assistant can propose a terminal command; the user reviews and approves
   it before execution.
4. Both assistants can see the command output and continue from the same
   project context.
5. Proposed code changes remain reviewable by the user, especially when both
   assistants touch related files.

## Interface direction

- Desktop: Copilot chat on one side, Kilo chat on the other, and the shared CLI
  in the middle.
- Small screens: allow the chats and terminal to be switched between without
  losing the shared session.
- Prioritize a clear, polished coding interface. Do not add generated
  decorative artwork; Danial plans to create the app's artwork himself.

## Scope and open implementation decisions

- The first goal is supervised collaboration between two assistants, not an
  autonomous agent swarm.
- The exact provider adapters, SDKs, and local/remote execution model still
  need to be selected and verified.
- The app should not claim to train an AI model by itself. It is intended to
  help build and coordinate the contest project; training workflows and
  organizing training notes can be added as separate, explicit capabilities.
- Keep execution human-controlled and make shared state, agent identity, and
  command results easy to inspect.

## MVP success criteria

- The user can see both conversations and a joint terminal in one workspace.
- Each assistant can receive a message or handoff from the other without the
  user copying it between chats.
- Both assistants can refer to the same approved terminal output and project
  context.
- No proposed command runs before the user approves it.
- The user can tell which assistant proposed an action and can review changes
  before accepting them.
