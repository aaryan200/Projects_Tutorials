# Issue-tracker story, task, or issue

**Job.** Make the work visible and trackable to people outside the session, and keep whatever
accounting the team runs on it correct.

Before anything else, `reference/publishing.md` governs what already exists at the destination
and when items get created. Read a sibling item here for **house style** — that is a different
read from checking what is already there, and both are needed.

## Settle before drafting

- **Item type** — story, task, bug, issue. It decides which fields are required.
- **Granularity — one item per function, not per thing you did.** A task is a capability
  someone could own end to end. It is not an entry from the transcript and it is not a
  component. Mapping a session onto items is a reduction; do the reduction.
- **Scope boundary.** Which parts belong to a later item instead. Rarely derivable.
- **State, assignee, and where it lands** on the board.

<example name="Tasks at the right granularity">
  <good>Static check on knowledge-repo pull requests
        Commit signing enablement for the distillation process
        Copilot instructions for the raw catalog</good>
  <bad>Add check.py · Wire the workflow file · Fix the runner permissions · Update the README</bad>
  <why>Each good title names a function, survives being read by someone who was not there, and
       would still make sense if the work had happened in a different order. The bad ones are
       the transcript, one line per thing that was done.</why>
</example>

## Sizing

**Estimates are the author's call and you cannot derive them.** The same work is written up at
different sizes depending on what the number is for, which is a decision only the author makes.

Never take a number from how long the work took in calendar time, how many commits or files it
touched, how much the scope "grew", or how long the write-up is. Every one of those measures
your session rather than the work.

**The anchor protocol.**

1. Propose a number for **one** item in the set, with a one-line reason — "static check, 3h: one
   script plus a workflow file".
2. Ask whether to hold, raise or lower it. That is the only question, and the answer is a
   policy decision, not a fact to look up.
3. Size the rest relative to the agreed anchor, and show the ratio — "commit signing is about a
   third larger than the static check, so 4h".

Story points work the same way, against the scale the team already uses. **Do not re-point an
item someone else has already sized.** If your proposal implies a different number than the one
on the board, say so in a line of its own and leave the field alone.

## Rules

- **Write for someone with no context of the conversation.** Describe the outcome and the
  requirement being met. A board reader is usually not in the repo, so class names, tool names
  and paths are noise there — say what the thing does instead.
- **The title names the function and cannot be read as a different one.** Check it against
  someone who only ever sees the board. "Distillation runner and gateway access" reads as
  infrastructure provisioning; the work was a script calling an agent SDK.
- **Keep the description high level.** What was done, not how the session got there.
- **Describe what actually happened.** Work that was ported, adapted or partly reused is
  described that way. Do not invent a deliverable to round out a list.
- Match the destination's house style — read a sibling item. Some boards run short
  problem/context prose rather than bullets. Where the siblings settle it, they win; where they
  do not, brief bullet points.
- An acceptance criterion paired with how to verify it is stronger than one on its own.

## Required fields

Never leave a required field blank, and never silently guess one. Propose values with the draft
so a single approval covers them — except any field carrying a number, which follows the anchor
protocol above and is called out separately.

Which fields are required depends on the tracker and its process template — read a sibling item
rather than assuming.

**Azure DevOps**, the author's current tracker:

- Tasks carry both an estimate and completed work. For a new active task the estimate is the
  forecast and completed work is zero; for a closed task completed work is the actual time.
- Stories carry story points, commonly on a Fibonacci scale. The number itself follows the
  anchor protocol above.
- A parent link is usually a separate call after creation, not a field on the create.
