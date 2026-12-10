# Report template

## Default

Short sentences in plain language, each claim linked to the page that shows
it:

> [<Failure mode>](link) is the one to fix first: `<why, as Step 1 picked it>`
> (`<requests>` of `<scored>` scored requests, `<rate>`; `<checked>`
> checked`<, a sample of 40 when more>`, `<set aside>` set aside). `<Every
> shape, largest first, one sentence each: what the model had and what it did
> instead, with the concrete detail of one linked example, then its count;
> what reached the user for the largest.>` `<The set-aside flags, grouped by
> why, one sentence per group: what happened in them and the rule or other
> defect that settles it, with its count and one linked example. When a third
> or more were set aside, add that the mode's description may be broader than
> the app's rules, and offer to add the behaviour the judge expected if they
> want it.>` `<The fixes that cover the shapes, in one or two sentences.>`
> `<One question: whether to make the change.>`

Short of the number Step 3 counted, the report opens with it ("Not finished:
`<checked>` of `<n>` checked"), and every fix in it is a hypothesis. A quick
look the user asked for says so instead.

One paragraph: no headers, tables or bullets. Numbers go in one parenthesis
per sentence; caveats and sizing limits go in the detail. A shape stated as
a label ("ranking errors (11)") tells the user nothing to act on: say what
happened.

## Detail, when the user asks

- **Shapes**: the table from [fix-design.md](fix-design.md), over the `<n>`
  requests with the mode checked, sample stated when one.
- **Flags checked**: one line per flag, linked, with its verdict and what
  the model had and did, or what happened and what settles it.
- **Evidence**: per conversation read, the linked request, what the user asked
  and the quoted turn where it went wrong; the clean one and what it did
  differently.
- **Root cause**: the mechanism and how sure you are, the evidence for it and
  what would disprove it; both causes when two are plausible.
- **Fixes**: the exact prompt wording, the tool or file and new behaviour, or
  the alternative model.
- **Constraints**: what the fixes keep unchanged.
- **How to verify**: the verification plan from [fix-design.md](fix-design.md).
