# Examples

Illustrations, not templates. Everything load-bearing is in SKILL.md; a case that looks nothing like these is still
covered by it. The companies, teams and products below are made up.

## A worked case: a meeting invite

**The setting.** An online marketplace. The user's team builds the **Order Assistant**, an AI agent inside the order
system: when an order fails a validation check, it suggests a fix, for example the correct product category (the
category decides the seller's fee).

**What was in front of the agent:** an invite titled "Order Assistant", from the product lead of the **Payouts** team,
with their engineering lead invited. The text: "We'd like to understand the Order Assistant and whether we can use it
for the first version of resolving mismatches in 4) Settlement & Payout reconciliation. Prototype: <link>. Since the
payment processor's settlement file doesn't include product categories, we'll use the Order Assistant to recommend
the correct category whenever a mismatch occurs."

**How the thinking went:**

> I have an invite in front of me, and I can read the user's notes, the design board, our code and docs, chats and
> the web. Title, who's invited, what it says. The other team's product and engineering leads, so this is their
> question, not a general one. They mention settlement files, categories and reusing our agent. There's a prototype
> link; I'll open it after I finish the text. Questions so far: what is a "mismatch" here, the amount in the
> settlement file versus the order? Why does a category matter for a payout, because fees depend on it? If they use
> our agent, do their orders have to exist in our order system for it to work? What help do they actually want:
> suggestions a person approves, like today, or an answer their system applies? How would they call it? And is it
> true that the settlement file has no category? Let me read the prototype and the board, and search for the rest.
> Some of these I can connect and will explain with sources; some I can't, so I'll give my likely readings and raise
> them. It's too much for one go, so the first part covers what the thing is and what everything else rests on.

**What the first reply contained:**
- Who was invited and their roles (looked up).
- What "4) Settlement & Payout reconciliation" is: a numbered flow on the Payouts team's design board, re-read
  because the board had changed the day the invite went out.
- A likely reading of "mismatch" (settled amount differs from the order's expected payout) and of where the category
  step sits in the prototype, each with its source, marked as readings where inferred.
- One checked fact that changes the picture: the settlement file carries the order id on every line, so the
  category is a lookup away. That opens a real question about whether an AI agent is needed at all.
- What was still unconnected (a diagram in the invite the agent couldn't see, so it asked the user for it), and the
  questions whose answers would change the next part.

## A first reply that fell into the pulls

On the same invite:
- **Concluded before the evidence:** "My recommendation for the first version is…", then a "sharpened"
  recommendation a turn later, hours before the call where the open questions would be answered.
- **Dived:** authentication between the two teams' cloud projects, token formats, a new endpoint for the Payouts
  service, while nobody knew yet what "use the Order Assistant" meant.
- **Asserted:** repeated "the settlement file doesn't include product categories" as fact. The file never had a
  category column, but it carries the order id, and the category is one lookup away.
- **Coined:** "a new mismatch skill for the agent", when the agent has nothing called a skill.
- **Dumped:** facts, three solution paths, a diagram, a recommendation and six questions in one reply.

## When the evidence settles it

The user: "The platform team says the old job scheduler is going away. Should our nightly report job move to the new
one? Let's think it through."

The notes and docs show: the old scheduler is switched off at the end of next quarter (the platform team's
announcement); the report job uses nothing the new scheduler lacks (its config: a daily time and one retry); and a
migration guide exists. Nothing here waits on anyone else's answer, so the reply says it plainly: yes, move it, with
those three facts and their sources. What's left is a date, the user's call, so it offers one sensible date and
asks for no more than that. No invented open questions.

## Altitude: what earns a step down

Early in a broad problem, go down a layer only for a fact that could change a high-level branch.

| Earns it (could change a branch) | Waits (solvable, or only matters once the direction is set) |
|---|---|
| Whether the incoming data already carries what the agent would infer: it decides whether an agent is needed at all | Authentication between the two systems |
| Which knowledge or rules the reused agent would follow, ours or theirs: it changes what "reuse" means | Which tool or endpoint to build |
| Whether the records in scope exist in the system the agent depends on | Retry rules, schemas, deployment |

## The same skill on a different case

The user: "I keep thinking our agent needs memory. Let's think about it." Nothing to read but the user's own
sentence. The first moves are the same: read their notes on the topic, note the questions it raises (memory of what,
for whom, kept where, read when, and what goes wrong today without it), check which ones the notes already answer,
and bring back the first part: what "memory" could mean here, what is known, and what only the user or their team can
answer. No design yet, because the questions that would shape it are still open.
