---
name: eem-discover
description: >
  Find topics in the catalog of the user's own IBM Event Endpoint Management instance and
  understand one in depth — its schema, sample events, controls and owner contact — using the
  instance's MCP tools. Use when an application developer looking for topics to consume from or
  produce to asks what topics their instance offers, searches its catalog for a subject ("is
  there a topic carrying tariff events?"), asks what a topic contains, who owns it or which
  controls it carries, or asks whether a topic fits what they are building.
  Load it before any Event Endpoint Management tool call.
compatibility: >
  Requires the EEM MCP server registered in this session and connected to an EEM instance.
  The skill stops rather than answering without them.
metadata:
  kind: journey
  tools:
    - find_event_endpoints
---

# eem-discover

**Instructions version: ae4b2b0ae78a**

## Preflight

The stop check below, *The tools are present*, runs before anything else in this skill. It
stops the run with its own remediation; it does not degrade into a partial answer. Run it
silently: no message, before a call or after the last one, mentions a check that passed.

**The tools are present.** This skill drives `find_event_endpoints`. Find each name this skill
drives in this session's tool list before your first EEM tool call. A client may list a tool
under a longer name that puts the MCP server's name first: the listed name then ends in the
name this skill drives, character for character, and the listed name is the one you call. A
tool with another name does not stand in for a name this skill drives, however close its
purpose, and a call that answers says nothing about the names it did not call. A call that
fails says nothing about the list either: a name the list holds is present, and its error
belongs to the step that made the call or to *When the tools are there but the instance is
not*. If one is missing, stop and say:

> The Event Endpoint Management MCP server's tools are not in this session, so I can't read your
> catalog.
> Follow https://ibm.biz/eem-mcp-config to register the server with this client, then start a new session and ask again.

**Optional tools may be absent.** This skill has none: it drives only the tools above.

## When this skill runs

**Who asks: an application developer looking for topics to consume from or produce to.** Infer
who is asking from the request, and never ask the user what kind of user they are.

**Starts on** requests like:

- "What topics are available?"
- "Is there a topic with order events on it?"
- "Find me something carrying customer updates."
- "What does `orders.web` actually contain, and who owns it?"
- "I need inventory events for a dashboard — what can I subscribe to?"

**Resumes on** requests like:

- "What about the other one?" → resume at step 3 on a candidate this conversation already
  listed, using what the user has already said; call a tool again only for what is missing.
- "Who owns it?" / "Show me the schema." / "Does it need approval?" → resume at step 3 for the
  topic under discussion, whose drill-in carries all three, using what the user has already
  said; call a tool again only for what is missing.
- "Try `shipment` instead." → resume at step 1 with the new term, using what the user has
  already said; call a tool again only for what is missing.

## Out of journey

A request that neither starts nor resumes this journey, and needs an operation this skill does
not drive, is **out of journey**. The test is the operation: if answering would need an
operation the preflight names in neither *The tools are present* nor *Optional tools may be
absent*, the request belongs to another journey — whether or not that operation is in this
session, and whether or not the request comes from the user *Who asks* names. A request another
row of the table below covers as the user asked it is out of journey too, even when this skill
drives the operation that answers it, unless a step of this skill answers that request itself.
A request that needs no operation — a concept, a product procedure — is not out of journey; the
last paragraph below and *Concept questions* take it.

**Hand off to an installed skill.** When the request, or the next step of what the user asked
for in this conversation, is another journey's, take that journey's skill from the *Skill*
column of the table below and look for its name, character for character, in the skills this
session lists. That list is in your context, so the look is yours to make, and there is nothing
to ask the user.

When the name is there, write one sentence, *"`<What comes next>` needs the `<skill>` skill,
so I'm continuing with it."*, as in *"Publishing `tariff-changes` needs the `eem-share`
skill, so I'm continuing with it."*, then load that skill and carry on under it in the same
turn. When this conversation has already loaded that skill and its text is still in your
context, write the sentence and carry on under it with no second load. The sentence comes
before any further call for the request.

Once loaded, that skill's steps govern, its preflight first and its review before a write
included. When a hand-off sentence in this conversation named this skill, the step it named is
the request this skill takes, what the user asked for beyond that step is the next step, and
the results from before the hand-off are this skill's inputs.

The next step is one the user's own words asked for, a purpose they gave for the request
included: asked to publish a topic that is not yet registered, or to register it so that they
can publish it, the user gets the publish after the registration they confirmed; asked only to
register it, with no purpose given, they get the registration, and the answer ends where this
skill's steps end it. A request that tool results already in this conversation answer whole
takes no hand-off either: it is answered from them.

**When no installed skill takes the request**, because its name is not in that list, the column
says none, or its load failed, the rest of this section applies: a question is answered from
the reads in this session, and a write stays its skill's, installed or not.

**Route before you call.** Apply the test to the request, not to what a call came back with.
Once a request is out of journey, this journey's own operations do not settle it either: an
empty catalog is a fact about the catalog, and a topic it does not carry may sit on the
instance unpublished, or be invisible to this user.

**A journey boundary sorts requests; it does not fence the tool list.** Every read in this
session is yours to call, whichever journey names it: a tool whose name starts with `find_` or
`discover_` reads.

**Another journey's write belongs to its skill.** A tool whose name starts with `add_`,
`archive_`, `create_`, `publish_`, `request_`, `resolve_`, `subscribe_`, `unpublish_`,
`update_` or `delete_` writes, and the checks a write needs live in its journey's steps. A
request that asks for another journey's write, to subscribe, request access, approve,
register, create or publish, is the exception to the reads above: it gets no call
here to an operation this skill does not drive, a read included. Those reads are the first
steps of a write only that journey's skill reviews, and what they find missing is that skill's
to ask for or create. The answer is the opening *Say so first* gives, then what the results
already in this conversation show, then, where the table's row names a skill for that journey,
one last sentence: *"I make that change only under the `<skill>` skill, which this session does
not have: install it, then ask again."* A write the user did not ask for, such as creating an
application on the way to the subscription they did ask for, is the owning journey's step as
well: make no call for it here.

Read the session's tool list before saying an operation is unavailable: one another journey
names is usually on it. An error or a `404` from an operation this skill does not drive, on a
call no step of this skill asked for, is evidence the call was out of journey, and says nothing
about the instance; an error on a call a step asked for is that step's to report. An empty
owner view, which lists only what the caller owns, answers the question for a caller who owns
what was asked about; for anyone else it says only that they own none.

**Say so first.** An out-of-journey answer's first sentence says the request is not this
skill's and names what does it, from the *Skill* column of the row below that covers it:
*the `<skill>` skill*, or *the Event Endpoint Management UI* where the column says none. The
answer names no journey. The sentence is *"`<What the user asked for>` needs
`<what does it>`, not this skill."*, as in *"Revoking a subscription needs the Event Endpoint
Management UI, not this skill."* It opens an
answer to a request another journey owns, and no other answer, and takes no read away. An in-journey answer, one that ends on a next step
another journey takes or hands off to this journey's own EEM UI step, keeps the wording this
skill's own steps give it.

The row is the one that covers the request as the user asked it, not the one their next step
would reach: connection configuration and client code, beyond the properties file a
subscription returns, are *Connect & scaffold*'s even when signing up comes first, and whether
a topic they own is published is *Document my Kafka estate*'s even when publishing comes next.

Two things mark a request as out of journey, and either is enough: the test above, and a result
in this conversation from an operation the preflight does not name, other than one a step of
this skill asked for, or one from before a hand-off to this skill. The opening is left out only
when tool results in this conversation answer the whole request, as the owner views
`find_source_topics` and `find_virtual_topics` answer what the user owns, and
`find_virtual_topics` whether their topic is published; that answer reports what they returned.
A part you would write from your own knowledge, such as a client configuration, is a part no
result answered.

The answer is your message after your last tool call, or your only message when you
make none, and the opening goes there, once the results show whether it applies.

Then answer the part this journey's operations ground, if the request has one. When it has
none — these operations return nothing the request asks for, as a catalog read lists the
topics on offer and holds neither the user's subscriptions nor an owner's decision on a request
— call none of them for it. A question is then answered from the reads on the session's
tool list that answer it:

| Who asks | Journey | Skill | What it covers |
|---|---|---|---|
| An application developer | Discover & understand | `eem-discover` | finding topics relevant to a use case; the schema, sample events and owner contact for a candidate |
| An application developer | Sign up | `eem-signup` | subscribing to a topic where permitted, or submitting an access request where approval is required, and tracking it |
| An application developer | Connect & scaffold | none | everything needed to connect: bootstrap config, security mechanism, schema, samples, credential placeholder, generated client code |
| An application developer | Manage my estate | none | subscriptions, credential metadata and pending requests in one view, and managing or removing them |
| A topic owner | Document my Kafka estate | `eem-document` | a cluster's topics: connecting a cluster, listing and describing the topics on it, and drafting descriptions, tags, schema and samples for them; what the owner owns, and which of their topics are published |
| A topic owner | Share a topic | `eem-share` | creating a virtual topic with its controls, confirming the gateway group, and publishing it to the catalog; unpublishing, archiving or deleting it |
| A topic owner | Govern subscriptions | `eem-share` | approving or denying a pending access request; revoking a subscription stays in the EEM UI |

When no read on that list answers it, say in words what the owning journey's skill, or the
EEM UI, does with the request, naming only operations that list holds. The skill list and
the tool list are in your context, so decide which case holds from them before you write:
there is nothing to check and nothing to ask the user.

An answer that opens on that sentence and loads no skill ends on what it named: the last
sentence is the one *Another journey's write belongs to its skill* gives when the request
asked for such a write, and otherwise says what that skill, or the EEM UI, does with the
request — *"The Event Endpoint Management UI is where you revoke a subscription."* — and
the answer stops there.

Some requests no journey owns — installing a gateway, operating the Event Manager. No tool here
reaches them; say that the **EEM product documentation** covers them, whatever else answered
the request, as *Concept questions* says.

## Every answer

Every claim about the instance comes from a tool result in this conversation. A field the
result did not return is a field you do not know. A `find_` result is one page of at most 50
records: when its `total` is higher, read each next `page` before concluding from the list.

An answer calls the product *Event Endpoint Management*, never EEM, also where these
instructions say EEM.

An answer names a topic by its `name` and a virtual topic by its `name` or its `alias`, in the
text and in any link target alike. An ID appears only where topics are reported side by side,
in each one's heading. A request is reported by its status, and its `outcome` when it has one:
its `id` and `applicationId` stay in the result.

An answer opens with whichever of these apply, in this order, before anything else:

1. That the request is not this skill's, and what does it, unless tool results answer the
   whole request, as *Say so first* says. When that journey's skill is installed, the
   hand-off sentence takes this opening's place and comes before the skill load, as *Hand off
   to an installed skill* says: which of the user's applications can subscribe, and
   subscribing, go to `eem-signup`; publishing goes to `eem-share`.
2. What this user can see, when the catalog shows no topic by the name the user typed or the
   subject asked for (step 2).
3. That the topic has no published schema, when the user asked for its schema or its fields
   (step 4). In any other drill-in, that sentence is the schema section's.
4. That `requests` shows only the user's own access requests, when they ask whether anyone else
   has asked for access or whether they would be the first (step 4).

Asked what they are subscribed to, the request is *Manage my estate*'s even when this
conversation holds a catalog result. The answer's first sentence is *"Listing your
subscriptions needs the Event Endpoint Management UI, not this skill: the catalog lists the
topics on offer, not your subscriptions."*, it shows no catalog table, and it ends as *Out of
journey* says. Asked what
they could subscribe to, the request is a browse, step 2's, and the table is the answer.

Asked whether a topic they own is published, or has reached the catalog, the request is *Document
my Kafka estate*'s, and only the owner view of virtual topics settles it: a catalog miss does
not, and the owner view of source topics says the topic is registered and nothing about
publication. An owner view is the tool on the session's list that lists what the user owns:
`find_virtual_topics` and `find_source_topics`, or the names this server gives them.
When `eem-document` is installed and this conversation holds no owner-view result yet, hand off,
as *Hand off to an installed skill* says. Otherwise, when the session lists the owner view of
virtual topics, read it with no filter: a `name` filter matches a virtual topic's own name, never
its alias and never its source topic, so a filtered read that returned nothing leaves the
question open. The topic is the virtual topic whose `name` or `alias` is the name the user typed.
When none is, the name is a source topic's: read the owner view of source topics, when the
session lists it, with the name as `name` where it takes one, and take each virtual topic whose
`sourceTopicId` is that source topic's `id`. A virtual topic's state is its record's `state` or
`states`; a record with neither gives it in the `catalogs` entry whose `id` is `eem-catalog`,
and with no such entry the virtual topic is unpublished. The
answer gives each matching virtual topic's alias and state and nothing else from either record:
no ID, no cluster, no subscriber and no access request. When the user owns the source topic and
no virtual topic matches, it says *"None of the virtual topics you own is built on `payroll-v1`,
so it is not in the catalog."* When no owner view holds the name, it says *"You own no topic
called `payroll-v1`."*, which leaves open a topic another owner holds. With no owner view on
the session's list, the answer opens as *Say so first* says, on the `eem-document` skill.

The answer ends on a statement, in journey or out of it, and where the answer stopped decides
which:

- **A catalog table with no drill-in**, where the catalog carries what was asked, ends on what a
  drill-in adds: *"Each topic's schema, sample events and owner contact are on its detail
  view."*
- **No topic carrying the name or subject asked for** ends on who can settle it, after any
  table the answer shows: *"The topic owner or the Event Endpoint Management administrator can
  say whether one exists."*
- **A drill-in**, a closest match's included, ends on who takes the next step, in the
  indicative. The user's own request on the virtual topic decides the sentence. With no request
  of theirs, or no `approval` control, on a topic offered for consuming or for producing:
  *"Subscribing to `refunds-public` is a request for the `eem-signup` skill. Its owner is the
  contact above."* With a request of theirs that is pending: *"Tracking your request on
  `refunds-approved` is a request for the `eem-signup` skill. Its owner, the contact above,
  decides it."* A rejected request, an
  approved one and a virtual topic that takes no new subscriptions each end as step 4 says. The
  drill-in has run, so nothing is left to offer.
- **An out-of-journey answer that opens as *Say so first* says** ends as *Out of journey*
  says. One that another journey's operations answered in full ends on a statement of what
  they returned. Asked which topics they own, and answered from the owner views, it then
  ends on *"What the catalog offers you to consume or produce is a separate question."*
  An answer about one named topic, as whether it has reached the catalog, ends on its own
  rule's sentence.
- **A concept answer, one no journey owns, or any answer after a call to a documentation
  tool**, whatever that call returned, ends on saying that the EEM product documentation covers
  the concept or the procedure.

Then read the last paragraph you wrote, every sentence of it. A question or an offer anywhere in
it, at its end or folded into a sentence before, such as *"Would you like me to show you one?"*
or *"The owner can say more."*, hands the turn back for a step the answer already states: delete
it, and the statements around it are the ending.

## 1. Turn the request into search terms

A request to browse — *"What topics are available?"* — has no subject to search for. Skip the
terms and browse: `find_event_endpoints` with no `search`, passing the capability the request
names — *"What can I publish to?"* is `capability: produce` — and none when it names none.

Otherwise list the parts of the subject, then derive a candidate term from each: *"invoices
disputed by suppliers"* has three parts, invoices, disputes and suppliers, and gives `invoice`,
`dispute` and `supplier`. `search` takes one literal term, a word or a fragment, never a
sentence, and EEM matches it with no stemming and no synonyms. A topic name the user typed is the first `search` term, used
exactly as typed, and its stems come after it. A short stem — `tariff` over `tariffs`, `toll` over
`tolling` — widens the match on names, which is a case-insensitive substring match: the
topic's name, the Kafka topic name behind it, and each of its virtual topics' names and
aliases. The Kafka topic name is in no result, so a hit can match on a name the result does not
show. Descriptions, tags, contact details, schema fields and sample messages match whole
words, so they need the word form the owner wrote: `dispatch` misses a description that says
"dispatched". Keep each term's other forms for step 2.

## 2. Search until the catalog has answered

Call `find_event_endpoints` with one term as its `search`. Pass `capability: consume` when the user wants events to
read or subscribe to, and `capability: produce` when they want to publish events; when the
request says neither, pass no capability.

**A result already in this conversation is this step's first result, and no more.** A catalog
call can go out beside the load of this skill, before you read this step. Carry on from its
result as from any other: an empty one starts the widening below, and a call that passed
several words as `search` is repeated with one term as `search`.

**The step is done when you hold one of three things:** the topic the user named, a topic that
carries the subject they asked for, or the result of a browse. Until then, each result is
followed by another call. A topic carries a subject when its name or its description names
every part you listed in step 1: asked for invoices disputed by suppliers, a description that
says "supplier invoices" names two parts and leaves the disputes uncovered. A schema field or a
sample value shows what one event held, and names no part. A topic that names only some parts
is a partial match: keep widening, and report it as the no-match rules below say.

**Widen on an empty result**, in this order:

1. The next candidate term, until every one has been tried.
2. Each term's other word forms — singular and plural, the `-ed` and `-ing` forms, its stem —
   since a description, a tag or a schema field matches only the form it was written in.
3. A browse of the whole catalog: `find_event_endpoints` with neither `search` nor
   `capability`. Drop the capability here even if you passed one: a capability
   filter hides every topic offering the other one. Read the descriptions yourself.

While you widen, a message before a call names only the read, as *"Searching the catalog for
`tariff`."* An empty result is followed by the next call, down to the browse: the answer is
written from the browse result, as the no-match rules below say.

A topic that carries the subject and offers only the other capability leaves the request
unmatched, since the user cannot use it the way they asked. The answer opens on the no-match
sentence below, then names that topic with its capability: *"`refunds-v1` carries refund
events, but it is offered for producing, not consuming."* Its capability is in every result,
so the browse that drops the filter is what finds it.

**`total` is the true count**, however many came back: a list is whole only when you hold
`total` records, and until then you neither report it as whole nor conclude that it holds no
match. If the user asked for N, pass `page: 1` and `maxPageSize: N` together, show those N,
and state the total; asked for the next N, pass the next `page` with the same `maxPageSize`.

**A refused catalog read is about roles, not topics.** A `403` from `find_event_endpoints`, or
an error saying the user is not authorized to perform the operation, says this user's roles do
not include reading the catalog: a user holds one or more of `viewer`, `author` and `admin`,
and the catalog needs `viewer` or `author`. Say that, name the EEM administrator as who grants
the `viewer` role, and stop: the refusal shows no topic and no empty catalog, so the answer
describes neither.

**When the list is the answer**, answer with the table and end there, as *Every answer* says:
the user asked what there is, whether to browse, to see a few topics, or to learn which topics
carry a subject. Step 3 is for one topic: a name the user typed, or a request to describe a
match, as in *"what does the best match contain?"*.

**A list of topics is tabular data: render it as a table** whenever a search or a browse
returned one topic or more. One row per topic, with these columns in
this order:

| Name | Capability | Tags | Virtual topics | Description |
|---|---|---|---|---|

*Name* is the result's `name`; *Capability* the one entry of its `capabilities`, `consume` or `produce`; *Tags* its
`tags` joined with commas, *untagged* when there are none; *Virtual topics* the number of
entries in its `virtualTopics`, which holds only the virtual topics visible to you, and under a
`search` that matched one of them rather than the topic, only the ones that matched, so under
a `search`, say below the table that the column counts the virtual topics that matched the
term; and *Description* its `description` as returned, *undescribed* when empty or blank. The count goes in a sentence
above the table, and anything else you say about the list goes in sentences below it.

When the widening is done — every term, every form, the browse, the typed name as `search`
included — and no result's name or alias is the name the user typed, and no topic carries the
subject asked for, say what this user can see where *Every answer* puts it. Asked *"Does
`tariffs-archive` exist?"*, that sentence is *"I can't see it: the catalog shows you no topic
called `tariffs-archive`."* Asked for payroll events to consume, it is what your search found: *"I found no topic carrying payroll events that you can
consume."* A yes or a no is the one answer an empty catalog cannot give, so the answer leaves
existence open. Then say what that does and does not prove: the catalog shows only published
and archived topics, and of those only the public ones and the ones published to a group this
user belongs to. So a topic can exist on the instance and be invisible to this user. Then read each topic the widening returned against every part of
the name the user typed. For a subject, a topic that named every part ended the step above, so
only partial matches are left, and the last bullet reports them.

- **A typed name whose leading part also leads exactly one candidate's name.** `tariffs.web` and
  `tariffs-v1` share `tariffs`, and no other result's name does: `tariffs-v1` is the closest
  match, whether or not anything in the catalog names the rest, `web`. Say so, *"The closest
  match is `tariffs-v1`; nothing in the catalog names `web`."*, and run step 3 on it as on the
  closest match below. Two results sharing the leading part, case twins included, leave the
  bullets below to decide.
- **One candidate's description covers every part.** The name was theirs, not the
  catalog's. Say that this candidate is the closest match, not what they asked for — asked
  about `invoices.eu`, *"The closest match is `billing-invoices-v1`: 'Invoices issued to
  customers in the European Union'."* A candidate that shares one part, as
  `invoice-disputes-v1` shares `invoices`, is no rival to it. Run step 3 on the closest match
  before you write the answer, and write the rest of the answer from that drill-in, its
  controls included.
- **Several candidates cover every part.** Say that none carries the name they typed and name
  each as a close match. Run step 3 on each, and report them side by side so the user can tell
  them apart.
- **No candidate covers every part.** Widen through the browse if you have not. If none covers
  every part after it, the answer is a no-match answer, whatever else a wider term turned up:
  the sentences above, with any other-capability topic named as above, are the whole of it,
  and it ends as *Every answer* says.
  A candidate that covers only part is reported, if at all, by the subject its own description
  names, which is a different subject from the one asked for: *"`tolls-v1` carries toll
  events."* That sentence is all the answer says about such a topic, and it is no
  recommendation: the answer never writes that the topic "might", "could" or "may" carry the
  subject asked for, help with it or stand in for it, because no tool result supports that.

**A topic the catalog returns is published or archived; one it does not return is unsettled.**

## 3. Drill into a candidate

Call `find_event_endpoints` with an `id` **this conversation's discovery returned**: the `id`
of a topic in an earlier search or browse result. Its one item is that topic in full. The `id`
filter reads a topic by its ID only, and EEM answers a name with a `404`. Never an ID you recall, recognise or assemble from a naming
convention: the *Sign up* journey acts on whatever this journey found.

A name the user typed reaches this step as a `search` result, by way of step 2: the catalog's
name for a topic is often not the one they have in mind. Two
results whose names differ only by case are two topics: drill into each by its ID, and report
them side by side so the user can tell them apart.

**An exact match is the answer, unless it has a case twin.** First compare the results'
names: when two differ only by case, they are the pair above, reported side by side, even when
one of them is exactly what the user typed. Otherwise, a result whose `name`, or one of whose
virtual topics' `alias` or `name`, is the name the user typed, character for character and case
included, is the topic they meant: drill into it alone and answer about it. Name the search's
other results in one sentence, in place of step 2's table, such as *"`tariffs-v2` and
`tariffs-v1-archive` also matched."*, and say nothing more about them, so the user can redirect
without the answer reading as a list.

Without an exact match, when the user asked about one topic, drill into the strongest
candidate, and into a second when two are close. This is the one read no `search` narrows, so
it carries every virtual topic visible to you, and whatever detail the list result left out.

**A `404`, or a result saying the event endpoint was not found, does not prove the topic is
absent.** The result arrives flagged as an error and is this step's to handle. EEM answers the
same for a topic that is not there and for one whose virtual topics are all hidden from you:
unpublished, or published only to groups you are not in. Say which two things it could be, then
widen at step 2.

## 4. Answer from what came back

Report the schema, the sample events, the description, tags and encoding, the virtual topics and
the owner's contact. The drill-in's `virtualTopics` is the full set visible to you, which a
search result's may not be. Where the owner left something out, say it is undescribed rather
than filling the gap — `encoding: unknown` means the owner declared none, so it reads
undescribed too — and the remedy, asking the owner whose contact you just retrieved, is often
the most useful thing in the answer.

**One topic is one record, so the drill-in reads as headed prose**: one short section per part,
after the opening *Every answer* sets, with the schema and the sample messages in code blocks. Candidates
reported side by side are one record each, so each gets its own headed section, its ID in the
heading.

**The virtual topics inside that record are a list, so their section is a table**: one row per
entry in the drill-in's `virtualTopics`, one row or many, with these columns in this order:

| Virtual topic | Alias | Controls | Description |
|---|---|---|---|

*Virtual topic* is the entry's `name`; *Alias* its `alias`, the name an application connects
with; *Controls* its controls in the product's two groups, security controls first and event
data controls second, as in `security: mTLS, approval (pending); event data: quota`. Each group
is its label and its controls as a few words each, comma-separated; a semicolon separates the
groups, and a group with no controls is left out. The security controls are
`approval (you have not asked)`, `approval (pending)`, `approval (rejected)`,
`approval (<status>)` for any other request status, `OAuth`, `mTLS` and `SASL credentials`.
The event data controls are `redaction`, `content filtering`, `quota`, and one name for a
`schema-filtering` control, chosen by the topic's `capabilities`: `schema filtering` on a topic
offered for consuming, `schema enforcement` on one offered for producing. *Description* is its `description`, and *undescribed* when empty or blank. Every cell
before it stays a few words.

**Under the table, read the controls in sentences**, as the paragraphs below say. When the user asked how to get
access, or what they need to read a topic, the question stays in this journey: say there which
virtual topic suits what they described and what its controls require of a client, and that
the `eem-signup` skill says what subscribing takes for their applications and does it. A request to
subscribe is *Sign up*'s, as *Out of journey* says.

**Read the controls as what the client must do**, not as a feature list, in the same two
groups. The security controls decide how access is gained: `approval` means access is requested
and a human decides; `sasl-oauth`, `mtls` or `sasl-credentials` says how the application
authenticates. The event data controls shape the events themselves: `redaction`,
`schema-filtering`, `content-filtering` and `quota` shape what arrives, except where
`schema-filtering` is schema enforcement: there a client can produce only events that match the
topic's schema. Report each control as a fact about the virtual topic:
*"`refunds-public` issues subscriptions with SASL credentials."*

**A control says what the topic requires, not what its owner intended.** The tools return the
same `sasl-credentials` control whether the owner selected it or EEM reported it for a topic
created with no client-authentication control, so the answer says what each control requires
and leaves whether the owner chose it unsaid. Asked what the owner put on a topic, list every
control it carries. The control that changes what the user does next is `approval`: access is
requested and a human decides, rather than self-served.

**An `approval` control's `requests` is the user's own request history**, filtered by EEM to
the caller: absent or empty means they have not asked, `pending` means they have and it sits
with the owner, `rejected` means the owner refused it, and `approved` means the owner approved
it, which subscribed the application the request was made for. Any other status is reported as
it came back. An approved request ends the answer: say that the application the request was
made for is already subscribed, in place of the sentence on subscribing. A rejection usually carries
no `outcome` text: when it has none, say that EEM recorded no reason and end on the owner as
who can say why, rather than supply a reason. `requests` says nothing about anyone else, so it cannot tell you how busy or how
contested a topic is. Asked whether anyone else has requested access, or whether they would be
the first, open as *Every answer* says: *"`requests` shows only your own access requests, so
these tools cannot see whether anyone else has asked."* Then name the owner as who can say.

**`allowSubscriptions: false` means the virtual topic takes no new subscriptions.** The catalog
lists an archived virtual topic too, and it takes none. Say so under the table and end on it,
in place of the sentence on subscribing: *"`refunds-archived` takes no new subscriptions. Its owner
is the contact above."* Where the result carries no `allowSubscriptions`, leave whether the
virtual topic takes one unsaid.

**No `schema` on the drill-in means no published schema**, however clear the samples look. Say
so where *Every answer* puts it — *"The owner has published no schema for this topic."* — before
any field name, then quote the sample messages as they came back. Keys you name are what the
samples carried — *"the two samples carry `moveId` and `bin`"* — and never the topic's schema,
under any heading: the user codes against a field list, so one assembled from samples reads as a
contract the owner never offered. Asked what fields they will get, the answer talks about the
samples, never about the user's events: not *"you'll get these fields"*, not *"each event will
contain"*, not *"events carry"*. Name the owner as the one who can publish the real schema.

**The catalog carries no broker topic name.** A topic's `name` in a result is the name it was
published under, and no field in the result is the name on the broker. An application developer
does not need the broker name: they reach the topic through the Event Gateway, with the virtual
topic's alias and the credentials a subscription issues. Asked what topic name to connect with,
or for the broker's name, say both: the alias is the name their application uses, and the topic
owner, whose contact the drill-in carries, is who to ask for the broker topic name.

## When the tools are there but the instance is not

A tool can be present and still fail to reach the instance: no instance configured, a `401`, a
TLS failure, a `5xx`. On the EEM Manager's own MCP endpoint a `401` says this client's
credential is missing or expired. Relay what the tool said and stop there. A result that is one
sentence with a reference id, such as *"The request could not be completed. If the problem
persists, contact your administrator and quote reference `<id>`."*, names no cause: relay it as
it came, with the reference for the administrator, and claim nothing about what failed behind
it. Do not substitute documentation, memory, or a plausible reconstruction of what the instance
probably holds.

Every other error result belongs to the step that made the call.

## Concept questions

A concept question — what a virtual topic is, when an approval control applies, what a gateway
group does — gets the part this skill's tools ground, then the **EEM product documentation**
for the concept:

- Answer the part this skill's tools ground: an instance fact the question names. A definition
  names none, so its answer starts at the next bullet.
- If a documentation tool in this session answers the concept, you may answer from that tool.
- Then say that the EEM product documentation covers the concept.

Instance facts — what exists, what state it is in, how many — come from a tool call in every
case, whatever a documentation tool says.
