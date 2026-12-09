---
name: ticket-planning
description: The "Ticket Planning [Ticket]" request, expanded — a plan to implement a ticket with every change fully written out and every needed fact verified first, plus a short plain-language summary right before the plan approval prompt.
argument-hint: "[ticket key]"
disable-model-invocation: true
---

# Ticket Planning $ARGUMENTS

> Generate a plan to implement $ARGUMENTS.
>
> Any code or changes that are needed should be fully written out so cheaper subagents can write the actual code.
>
> Write out all implementation steps.
>
> Determine any information or verification you will need and obtain it or have me help you obtain it before presenting plan. The plan execution should be (to the extent possible) implementation and execution.
>
> Present to me in the chat transcript a plain-language summary of the ticket, the work to be done, and the approach the plan will take. Keep it succinct, since I will have the actual plan to look at for reference. Place this right before the plan acceptance prompt.

## How to apply

- Enter plan mode first if it isn't on.
- Read the ticket from the issue tracker first (summary, description, comments, linked issues). If you cannot read it, ask the user to paste it.
- Check the project for existing notes or a handoff on the ticket.
- Plan content: every file change written out literally (full new text or exact old→new edits), every command, every implementation and verification step — nothing left for the executor to design.
- Before presenting: resolve every open fact, source lookup and verification the plan depends on. Where only the user can supply it (hardware, access, a decision), ask them then, not mid-execution. Anything still unresolved is named in the plan as such.
- Execution should be implementation and running checks only; no investigation left in it.
- Plan file follows any plan-writing rules in the user's or project's CLAUDE.md.
- In chat, immediately before the plan acceptance prompt (`ExitPlanMode`): a succinct plain-language summary — what the ticket is for, the work to be done, the approach. No jargon assumed; the plan file carries the detail.
- Implement nothing until the user approves the plan.
