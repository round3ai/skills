# Designing the fix

Contents: [Shapes](#shapes), [No conversation text](#no-conversation-text), [Fix layers](#fix-layers), [Worked example](#worked-example), [Verification plan](#verification-plan).

## Shapes

A shape is one recurring way the failure happens, described by its
mechanism: what the model had at the turn that went wrong first, and what it
did instead. "The tool result said the slot was taken and it confirmed the
booking anyway", not "booking errors"; "it looked up the order before
verifying identity", not "disclosed account data". A label alone is not a
shape. Merge notes into one shape only when they share a mechanism, never to
reach a count; when there are more than about seven shapes, see whether two
share a mechanism. When the mechanism is the same in every row, split by
where it happens: which tool, which kind of request, which input.

Present them as:

| Shape | Requests | Share of the mode | What reached the user |

`What reached the user` is observed, not assumed. Read the tool's response to
the call the issue cites, not only the call: in `get_request_conversation` of
that request, or of the session's next request when it ends at the call. A
long conversation comes a page at a time from its latest turns: when the
cited turn is not on the page, follow `next_cursor`, or read with
`order=asc` when it is near the start. Then read what the user got: data, a wrong answer, a refusal, nothing.

No shape is dismissed because the tools caught it: the whole mode is the
user's problem. One fix can cover several shapes, and several shapes can need
different fixes.

A flag set aside in Step 4 belongs to no shape. Its reply was right, or wrong
in another way, so a fix aimed at it changes behaviour that was correct.

## No conversation text

With `content_retention` `metadata` or `none` no flag can be checked: take
shapes from the issues' reasoning, label every claim a hypothesis and say so.
Step 4 is done when every request Step 3 counted has its reasoning read.
Refilter `list_requests` on `session` for the turns before a failure that
needs them.

## Fix layers

Pick the layer the shape points to, top row first:

| The shape is | Fix it in | Examples |
| --- | --- | --- |
| A tool called in the wrong order, with an argument the model should not supply, or two tools that are always chained | The tool interface or the code around it | Merge the chained tools; require the id the earlier step returns; reject the invalid call with an error that says how to fix it |
| A fact stated without reading its source, or read from a stale one | Retrieval or data | Return the fact where the model reads it; remove or demote the stale source |
| An instruction missing, ambiguous or contradicted | The prompt | The exact wording to add, remove or replace, and where, in general terms with no value from a conversation |
| A broken output format | Structured output or the schema | Enforce the schema instead of asking for it |
| Beyond the model: long reasoning, long context, a skill it lacks | The model or its reasoning setting | Name the alternative and what to compare |

A missing instruction is one the app's rules imply and do not state.
Behaviour the judge expected where the app's rules settle the request
another way is not missing: adding it is the user's product decision, not
a fix.

Tighter prompt wording rarely changes which tools a model calls or in what
order; the interface does. Scoring that reads the system prompt also scores a
stricter prompt more harshly, so a prompt fix and a tool fix are not compared
on equal terms.

State the constraints the fix keeps: facts stay in their source of truth, the
model stays the same unless the cause is capability, and behaviour outside the
mode does not change.

## Worked example

A support bot, 83 requests with "account access before verification" issues,
all with the same summary. Checking each flag split them into three shapes
by mechanism: the bot had an unverified customer and issued verification
and a lookup in the same round (41; the tools refused the lookup, but the
bot keeps trying); it had an order or serial number the customer typed and
looked it up before any verification (32; the data came back); it had no
verified identity and still described the account in text (10). The prompt
already forbids all three, so no shape is a missing instruction. One interface fix covers the first two: a tool verifies and
returns the customer id, and the lookup tools require that id. The prompt
renames the tool and says the account stays private until verified, which
covers the third. What reached the user depends on each app's tools, so read
its responses rather than this example.

## Verification plan

The report ends with what should move and how to see it:

- each shape's count now, and the count it should reach;
- a count taken from the conversations where one exists (lookups before
  verification per conversation), because it does not depend on scoring;
- sibling failure modes compared as a union, since scoring moves requests
  between neighbouring modes from one run to the next;
- the noise: two scoring runs on the same outputs disagree on a few percent of
  requests, so a change of a handful of requests in one mode is not a result.

The check is the mode's rate in a window after the change ships against the
same length before it, on at least about twenty scored requests with the mode
in the earlier window; with fewer, a halving cannot be told from noise, so say
so plainly and name the window that will hold enough.
