# Publishing — writing to a real destination

Everything here applies the moment you are about to change something outside this
conversation: a wiki page, a work item, a PR body or comment, a board field. These steps cost
the most when skipped, because the result is visible to other people and has to be undone in
public.

## Draft first, create second

A request to write something *for* a destination is an instruction to draft. A request to
create, post or file it is an instruction to publish — and publishing still waits for approval
of the draft.

**Never create and populate in the same turn as the first draft.** When one sentence names
both the writing and the creating — "create the PR and use the skill for the description" —
that is still draft-first: show the body, get a yes, then write it.

Creating an empty container early is fine when the user asked for it and something depends on
it, such as a draft PR that has to exist for CI to run. The body is gated, not the shell.

## Never overwrite what you did not fetch

Before sending a full body to a destination that already has content, fetch that exact content
in this turn. If you did not fetch it, you may not replace it.

What gets destroyed is never in your own draft, which is why this is easy to miss: images and
attachments uploaded through the destination's editor, links someone added, edits made by
another person since you last looked. Change the part named and leave the rest untouched.

## Check what already exists, then ask

Before proposing to create anything, look at what is already there — the children of the
parent, the pages under the section, the current description and its fields.

Say what you found, then ask which way to go:

- **Extend** — fill in the items that already exist rather than creating new ones
- **Replace** — the user has said to ignore what is there and start clean

Both are common and you cannot tell them apart from the artifact alone. Creating a duplicate,
and inheriting wording the user wanted dropped, are the same mistake in opposite directions.

## A go-ahead approves what you showed

"Go ahead", "agreed", "do it" approve what was on screen. They do not approve a field you
changed that was never discussed — an estimate, a state, a size, a label.

If a proposal touches a field the user has not looked at, call it out on its own line, or
leave the field alone.

## Stay inside the ask

Map only the work in scope. Do not propose items for adjacent, future or follow-up work, do
not set parent links or area paths the user owns, and do not add a "worth tracking separately"
note unless asked. If something genuinely looks untracked, say it once, in one line, after the
proposal — and drop it when told.
