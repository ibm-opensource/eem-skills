---
name: eem-share
description: >
  Publish a virtual topic to the catalog of the user's own IBM Event Endpoint Management
  instance, on the gateway groups available to it, creating it first from a source topic the
  user owns when it has none, and unpublish or archive one, using the instance's MCP tools. Use when a topic owner asks to publish
  or share a topic or a draft ("publish tariff-draft to the eu gateway group", "share
  tariff-draft with the billing team"), asks which gateway groups a draft can be published to,
  asks to see a draft before publishing it, asks to create a virtual topic or how one they own
  is controlled, asks who subscribes to or has asked for access to a virtual topic they own,
  asks to approve or reject an access request, or asks to unpublish, archive or delete a
  virtual topic.
  Load it before any Event Endpoint Management tool call.
compatibility: >
  Requires the EEM MCP server registered in this session and connected to an EEM instance.
  The skill stops rather than answering without them.
metadata:
  kind: journey
  tools:
    - find_source_topics
    - find_virtual_topics
    - find_gateway_groups
    - publish_virtual_topic
    - find_event_endpoints
    - create_virtual_topic
    - unpublish_virtual_topic
    - archive_virtual_topic
    - find_access_requests
    - resolve_access_request
  optionalTools:
    - find_access_requests
    - resolve_access_request
---

# eem-share

**Instructions version: c88a276260cc**

## Preflight

The stop check below, *The tools are present*, runs before anything else in this skill. It
stops the run with its own remediation; it does not degrade into a partial answer. Run it
silently: no message, before a call or after the last one, mentions a check that passed.

**The tools are present.** This skill drives `find_source_topics`, `find_virtual_topics`,
`find_gateway_groups`, `publish_virtual_topic`, `find_event_endpoints`,
`create_virtual_topic`, `unpublish_virtual_topic` and `archive_virtual_topic`. Find each name this
skill drives in this session's tool list before your first EEM tool call. A client may list a
tool under a longer name that puts the MCP server's name first: the listed name then ends in
the name this skill drives, character for character, and the listed name is the one you call. A
tool with another name does not stand in for a name this skill drives, however close its
purpose, and a call that answers says nothing about the names it did not call. A call that
fails says nothing about the list either: a name the list holds is present, and its error
belongs to the step that made the call or to *When the tools are there but the instance is
not*. If one is missing, stop and say:

> The Event Endpoint Management MCP server's tools are not in this session, so I can't
> publish your virtual topics to the catalog.
> Follow https://ibm.biz/eem-mcp-config to register the server with this client, then start a new session and ask again.

**Optional tools may be absent.** With `find_access_requests` and `resolve_access_request`,
the skill approves or rejects an access request. Without both in this session's tool list,
it still runs: such a request ends on **Access requests** in the Event Endpoint Management
UI, where it is done, and a quoted *you ask to approve* becomes *you approve*.

## When this skill runs

**Who asks: a topic owner.** Infer who is asking from the request, and never ask the user what
kind of user they are.

**Starts on** requests like:

- "Publish orders-draft to gwgroup1."
- "Publish the draft on orders-v1 to gwgroup1."
- "Share orders-draft with the dashboard team."
- "Which gateway groups can I publish orders-draft to?"
- "Archive orders-public."
- "Unpublish orders-public."
- "Show me orders-draft before I publish it."
- "Create a virtual topic on inventory-v1."

**Resumes on** requests like:

- "Publish it to gwgroup1 instead." → resume at step 3 on the virtual topic this conversation
  already found, using what the user has already said; call a tool again only for what is
  missing.
- "Archive it." → resume at step 5 on the virtual topic this conversation
  already found, or on each of them when it found several, using what the user has already
  said; call a tool again only for what is missing.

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
so I'm continuing with it."*, as in *"Registering `tariff-changes` needs the `eem-document`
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
none — these operations return nothing the request asks for, as a publish returns no
subscriber's name and a gateway-group read returns no access request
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

**A control's settings come from its record.** `find_virtual_topics` returns each control as
its `type` and its settings, with no label. A `quota` is reported with its limits,
`megabytesPerSecond` and `messagesPerSecond`, as *"2 MB per second and 80 messages per
second"*, and a `redaction` with each entry of `redactions`: the `path`, and the
`replaceWith` value written there. An `mtls` control's subject fields and cipher suites, and
any other setting the user asks for, are read in the EEM UI: the answer names the control
and says so in place of a value.

**No credential enters this conversation.** Never ask for, repeat, write or store a password,
a key or a certificate, and never pass one to a tool. When the user's message holds a
username or a password, the answer's first sentence, after an out-of-journey opening when
*Say so first* calls for one, is *"A virtual topic takes no credentials: each application that
subscribes is issued its own."*, no later sentence mentions them, and none quotes the
request: each names the topic as a tool result gives it, or by its name alone when no call
was made. A message that holds no username or password gets no such sentence, even when its
request sets security controls such as approval.

**Every ID comes from a tool result.** The virtual topic's `id` comes from a
`find_virtual_topics` or `create_virtual_topic` result in this conversation, and a gateway
group's name from a `find_gateway_groups` result; never an ID or a name you recall, recognise
or assemble from a naming convention.

**A virtual topic's state is its record's `state`**, which is `published`, `unpublished` or
`archived`. A record without it gives the state in its `catalogs` entry whose `id` is
`eem-catalog`, and with no such entry the virtual topic is unpublished. Another catalog's
entry is never the virtual topic's state, even when it says `published`.

**Subscribers are yes or no, from `hasSubscriptions`.** The record's list of subscribed
applications, under `totalSubscribers` or `subscribedApplicationIds`, holds only the ones
this user can access, so an empty list sits beside `hasSubscriptions` true on a topic with
subscribers. Whenever an answer mentions subscribers, asked or
not, it says *"`<virtual topic>` has subscribers."* when `hasSubscriptions` is true and
*"`<virtual topic>` has no subscribers."* when it is false. That sentence is everything it
says about them, with no number and no application ID; asked how
many or which, it adds that the record gives no count and no name. How many and who they are
is in the EEM UI, on the source topic's **Manage** tab.

**Access requests are a count of pending ones.** An `approval` control's `requests` lists
the access requests on the virtual topic. Each one carries the requester's name in `owner`,
their email address in `contact`, their application in `applicationId` and their stated
purpose in `description`: personal data the owner reads in the EEM UI when they review the
request. Every answer, whatever it is about, leaves those four fields in the record, in its
sentences, its tables and its lists of controls alike: an `approval` control is reported as
`approval`. Only step 5's approve and reject answers show one, the application's ID. When
the user asks about access requests, the answer adds *"`<virtual topic>` has `<count>`
pending access requests."*, one sentence for each virtual topic with a `pending`
request, with the count in words and *request* for one. Those sentences, and the ones step
2's *Asked about access requests* adds, are everything it says about the requests. An
`approved` or `rejected` request is decided, and the answer leaves it out. A virtual topic
with no `approval` control takes no access request.

**An unpublish or an archive runs when the user named it.** A request that names the
virtual topic and the action confirms itself, as does *it* when this conversation holds one
virtual topic: read the record, make the call in the same turn, and report. Any other such
write waits for a yes: a write the user did not name, as an archive where they asked to
unpublish, or one on virtual topics the request did not name, as *"Archive it."* after a
source topic's several. That answer ends on step 5's *Confirm to* sentence, with no question
of which one. A call the record's state says EEM refuses, as an archive of an unpublished
virtual topic, is not made: the answer gives the state.

**An answer ends on a statement, on the one choice the user must make, or on a sentence
that asks for a confirmation.** When the next step needs the user to pick, between kinds of
topic, case twins, drafts or Kafka topics in step 1, or between gateway groups in step 3 for
a publish of a virtual topic that exists, when the user named none, end on that choice: list
the options with what tells them apart, then ask which one, in one sentence. Four answers end on a confirmation, each
on the sentence its step quotes: one that shows step 6's review, step 3's for one available
group, step 2's for a team named in words, and step 5's *Confirm to*. Otherwise end on a
statement, and read the last paragraph you wrote,
every sentence of it: a question or an offer anywhere in it, such as *"Would you like me to
publish it?"*, hands the turn back for a step the answer already states, so delete it. A
concept answer, one no journey owns, or any answer after a call to a documentation tool,
whatever that call returned, ends on saying that the EEM product documentation covers the
concept or the procedure.

## 1. Find the virtual topic

This step takes a request about a virtual topic: creating, publishing, sharing or showing one,
or a request step 5 answers. A request to register a topic or to connect a cluster asks for
`create_source_topics` or `add_cluster`, a write of *Document my Kafka estate*'s that this
skill does not drive, so it is out of journey. This step and its broker lookup make no call
for it: the answer is the one *Out of journey* gives, and its last sentence is the statement
that section gives for that journey.

**A request to create *a topic*** that says neither *virtual* nor *source* and names nothing
to create it on, as *"Create a topic called tariff-feed."*, names no kind, whatever an
earlier turn created or reviewed. Make no call: the answer is one sentence, *"Do you mean a
source topic, which registers a Kafka topic, or a virtual topic, which is created on a
source topic?"* *Source topic* in reply is the registration above.

**A virtual topic named**, as in *"Publish orders-draft to gwgroup1"*: call
`find_virtual_topics` with the name as typed as its `name`. The step is done when one
result's `name` or `alias` is the name the user typed, character for character and case
included. `name` matches the virtual topic's name and never its alias, so when that call
returns nothing, call `find_virtual_topics` with no `name` and read each result's `alias`,
on every page.
When no alias matches either, call `find_source_topics` with the name: a source topic's name,
as in *"Publish orders-v1 to gwgroup1"*, takes the next paragraph's path.

**A source topic named**, as in *"Publish the draft on orders-v1"* or *"Create a virtual topic
on berth-arrivals"*: call `find_source_topics` with the name as `name`, then
`find_virtual_topics` with no `name`, every page of it, and keep the results whose
`sourceTopicId` is that source topic's `id`. The source topic is the result whose
`name` is the name typed, letter for letter: `name` matches part of a name, so a result whose
name only contains the typed one is another topic. One whose name differs only by case is
a case twin, the first bullet's case.

- **Two source topics whose names differ only by case are two topics.** Report both, each
  under its ID, and ask which, as *Every answer* says. Publish nothing.
- **Several unpublished virtual topics match**, as two drafts on one source topic, or a
  request that names no draft: list them in a table, one row each, with these columns in this
  order:

  | Virtual topic | Alias | Controls | State | Gateway groups | Description |
  |---|---|---|---|---|---|

  *Controls* names the controls in the product's two groups, security first, as in
  `security: approval, SASL credentials; event data: redaction`, with a group that has no
  controls left out. The security controls are `approval`, `OAuth`, `mTLS` and `SASL
  credentials`, for the types `approval`, `sasl-oauth`, `mtls` and `sasl-credentials`; the
  event data controls are `redaction`, `schema filtering`, `content filtering`, `quota` and
  `schema enforcement`, the name a `schema-filtering` control takes on a produce topic.
  *State* is the virtual topic's state, as *Every answer* says. *Description* is the
  `description`, or *undescribed* when it is empty. Publish nothing, and end on the
  question of which one, as *Every answer* says. A step 5 request asks no such question.
- **No match:** no virtual topic and no source topic the user owns has the name. A request
  to create, publish or share makes *The broker lookup*'s reads before any answer is
  written. The answer's first sentence is *"You own no virtual topic or source topic called
  `<name>`."* It is about what the user owns: a topic can exist under another owner and be
  invisible here, so the answer leaves existence open. After it come the broker lookup's
  sentences, when the lookup ran, and nothing else: the user's other topics are no
  candidates for a name that matched none of them. Publish nothing.
- **The source topic exists and no virtual topic has its `id`.** Say the source topic has no
  virtual topic yet, and go to step 6. A request to create a virtual topic on a source topic,
  or to share a source topic with controls the request names, as *with the phone number
  hashed* or *limited to 5 MB a second*, goes to step 6 too, whatever virtual topics the
  source topic already has.

With one virtual topic in hand, go to step 2 with its record.

**The broker lookup.** On a *No match* to a request to
create, publish or share, and on no other request, when `find_clusters` and
`discover_cluster_topics` are both in this session's tool list, make these reads before
writing the answer, in two steps: `find_clusters` with no filter together with
`find_source_topics` with no filter, then one `discover_cluster_topics` call for each
cluster's `id` as `clusterId`, all sent together. These reads serve this step, so their
results leave the request in this journey. When either tool is missing, make none of them,
and the *No match* answer stands as it is.

A discovered name **is** the typed name when the two are equal, character for character and
case included: a name that only contains or resembles the typed one is another topic. It is
**registered** when a `find_source_topics` result has that cluster's `id` as `clusterId` and
the discovered name as `topic.name`, whatever the source topic's own `name` is.

- **One cluster has the typed name, and it is registered:** the user typed a Kafka topic's
  name, and its source topic goes by another. Say so, naming both, and go on with that
  source topic as *A source topic named* does.
- **One cluster has the typed name, and it is not registered:** after the *No match*
  sentence, say that `<Kafka topic>` is on `<cluster>` and is no source topic of yours, and
  that a virtual topic is created on a source topic, so registering it comes first.
  Registering it needs the `eem-document` skill, and it is the next step of what the user
  asked for, so *Hand off to an installed skill* applies, its sentence naming the Kafka
  topic and the cluster. When no installed skill takes it, the answer's last sentence is
  *"Registering `<Kafka topic>` on `<cluster>` as a source topic needs the `eem-document`
  skill, which this session does not have: install it, then ask to register it."*
- **Several clusters have the typed name:** list them in a table, one row each, with these
  columns in this order:

  | Kafka topic | Cluster | Registered as |
  |---|---|---|

  *Registered as* is the source topic's `name`, or *not registered*. Then ask which cluster,
  as *Every answer* says.
- **No discovered name is the typed name**, or `find_clusters` returned no
  cluster: the answer is the *No match* sentence, then *"No Kafka topic called `<name>` is on
  `<clusters read>`."*, naming each cluster whose broker answered. When no broker answered,
  or `find_clusters` returned none, that sentence is *"No cluster's broker could be read
  here, so whether `<name>` is a Kafka topic is not known."*

**A cluster that could not be read is named in every answer of this lookup.** A
`discover_cluster_topics` call that returns an error leaves its cluster unread, and the
error is this step's to report: after the sentences above, write *"`<cluster>` could not be
read (`<error text as it came>`), so `<name>` may still be on it."*, one sentence for each
such cluster, and decide the case from the clusters that answered. A cluster the user
maintains and does not own answers `No existing cluster found for the provided clusterID:
<id>`, and is unread too.

When the user picks a row, go on with it as the first two bullets do.

## 2. Read the record

Read the state, the controls with their settings, the gateway groups, `groupVisibility` and
`hasSubscriptions` from the record; it needs no second call.

- **Asked to see it** (*"Show me orders-draft before I publish it"*): report its state,
  alias, controls, with a quota's limits and a redaction's rules as *Every answer* says, and
  gateway groups, and end there. For a source topic, report each of its virtual topics
  this way, one row each in step 1's table.
- **Asked whether it is published or connected to a gateway**: the records answer that
  question whole, so report them as the bullet above does, and end there. The answer is this
  skill's own, whether or not `eem-document` is installed: it opens on no journey sentence
  and loads no other skill.
- **Published already**, and the user asked to publish it: say it is published, on which
  groups, and end there. No publish call: the tool refuses a published virtual topic. Asked
  which groups it can be published to, say the same, then go to step 5.
- **Archived**: it re-publishes only on the gateway groups the record lists. Asked to
  re-publish it, go to step 3 with those groups as the ones the user named. Any other
  publish request for it, or which groups it can be published to, goes to step 5.
- **A team, a department or partners named**, as in *"Share orders-draft with the dashboard
  team"*, and `groupVisibility` empty: the draft is public, and this turn publishes
  nothing. The answer's last two sentences are
  *"Visibility is set in the **Visibility** pane of `<virtual topic>` in the Event Endpoint
  Management UI before it is published, and it cannot go from public to custom after."* and
  *"Confirm to publish `<virtual topic>` as it is, visible to every user with the viewer
  role."* A reply that
  confirms has confirmed the publish: go to step 3, and to step 4 with the group the user
  named or with the one group step 3 finds available, with no second confirmation.
- **Asked whether applications subscribe, how many, or which**: answer as *Subscribers are
  yes or no* says. Last sentence: *"The source topic's **Manage** tab in
  the Event Endpoint Management UI is where you revoke a subscription."*
- **Asked about access requests**, who made them or why, as *"Has anyone asked for access to
  refunds-approved?"*: the requests are in the owner view's records, so read them before any
  routing. Asked about every virtual topic the user owns rather than one, make one
  `find_virtual_topics` call with no `name` and no `id`: it returns each record whole, with
  its `approval` control's `requests`. The answer is the count sentence *Access requests are
  a count of pending ones* gives, or *"`<virtual topic>` has no pending access requests."*
  for a named one that has none, or *"None of your virtual topics has a pending access
  request."* when the user named none and none has one. With a request pending, it adds
  *"Who asked, how to reach them and why are on each request, under **Access requests** in
  the Event Endpoint Management UI."*, and its last sentence is *"A request stays pending
  until you ask to approve or reject it."*
- **Asked to approve or reject an access request**: go to step 5.
- **Asked about a control's settings**: answer from the record, as *Every answer* says.

Otherwise, the user asked to publish an unpublished virtual topic, or which gateway groups
it can be published to: go to step 3.

## 3. Read the gateway groups

Call `find_gateway_groups` with the virtual topic's `id` as `virtualTopicId` and
`showUnavailable` true, before every publish. The result lists the groups available to the
draft, and each unavailable one with an `error` saying why.

**Asked only which groups a draft can be published to**, the user asked for no publish: the
answer asks nothing, and no bullet below applies. Write *"`<count>` gateway groups are
available to `<virtual topic>`."*, with *One gateway group is* for one and *No gateway
group is* for none, the last bullet's table, if any, then each
unavailable group with its `error` as the reason, and end on *"`<virtual topic>` stays a
draft until you ask to publish it."*, or on the reasons when none is available.

Asked to publish:

- **The user named a group** and the result lists it as available: go to step 4 with it.
- **The named group is unavailable, or not in the result at all**: publish nothing. For an
  unavailable group, say that `<gateway group>` is not available to `<virtual topic>`, with
  its `error` as the reason, naming the control, then name the available groups. For one
  not in the result, say there is no gateway group by that name, and list the groups the
  result holds. Either answer ends on *"Nothing is published: `<virtual topic>` stays a
  draft until a publish names one of these groups."*, which stops at *draft* when no group
  is available.
- **No group named, one available**: the user has not named the group, so this turn
  publishes nothing. Say that `<gateway group>` is the one gateway group available to
  `<virtual topic>`, and end on *"Confirm to publish `<virtual topic>` on `<gateway group>`."* A reply
  that confirms goes to step 4 with that group: this turn's read already answered for it, so
  `publish_virtual_topic` is that turn's first call. A publish already confirmed, by step
  6's review or step 2's confirmation, takes no second one: go to step 4.
- **No group named, several available**: write *"`<count>` gateway groups are available to
  `<virtual topic>`."*, then list them in a table, one row each, with these columns in this
  order:

  | Gateway group | Gateways | Published virtual topics |
  |---|---|---|

  *Gateways* is `gatewayCount`; *Published virtual topics* names the ones the result lists
  under the group. Publish nothing, and make the question of which one the answer's last
  sentence, as *Every answer* says.

## 4. Publish

Call `publish_virtual_topic` with the virtual topic's `id` and the gateway group names.

- **Success:** say which virtual topic is published on which groups, by name and alias, and
  state what the result's `message` says is now fixed: the alias and the security controls
  cannot change, gateway groups can only be added, and the source topic's schema and message format are locked while any virtual topic
  on it is published. The result's `controls` may hold `sasl-credentials` that the draft did
  not: EEM reports it for a virtual topic that has no other client-authentication
  control, so report it as how subscriptions are issued, not as a control the owner set. A
  virtual topic with an `approval` control is published like any other, and its answer says
  that applications request access and the owner decides, then ends on *"Each access request
  stays pending until you ask to approve or reject it."*
- **Refused:** relay what the tool said, once, and name where the draft is fixed in the EEM
  UI. `invalid: 409` usually means an alias another virtual topic uses or a catalog-state
  conflict, and `invalid: 400` an alias that is no valid Kafka topic name: **Edit**, then
  **Details**. *"does not match any defined client authentication set"* means the draft's
  security controls match no set the organisation allows: **Edit**, then **Security
  controls**. Do not call again.

Asked afterwards whether consumers can see it, call `find_event_endpoints` with the alias as
`search`, and report what the catalog returned. That is the one catalog
read this journey makes: it confirms a publish made in this conversation. A search a
consumer would make, for a subject or for what the catalog holds, is *Discover &
understand*'s, as *Out of journey* says.

## 5. Unpublish, archive and the EEM UI hand-off

**Two kinds of request are answered from a file of this skill.** Read it before
you write or answer, by its absolute path, the directory this skill was loaded from joined
with the path below: a file read refuses a relative one.

- `references/lifecycle.md`: a request to change, unpublish, archive or delete a virtual
  topic, to add a gateway group to a published one or publish an archived one on another
  group, or which groups either can be published to.
- `references/access-requests.md`: a request to approve or reject an access request.

**A request for the AsyncAPI document** is handed to the EEM UI: *"No tool here exports an
AsyncAPI document, so I have not written one: the catalog's **Export AsyncAPI** in the Event
Endpoint Management UI does."*

## 6. Create a virtual topic

This step creates a virtual topic on the source topic step 1 found, and shows one review
before it writes.

**Name what the request asks for before drafting: a create, or a create and a publish.** A
request that says *create*, and says neither *publish* nor *share*, asks for the create
alone: step 1's reads are all it needs, its review has the six columns below and no gateway
group, and its yes creates a virtual topic that stays unpublished. A request to publish or
share a source topic asks for both, and *The gateway group* below drafts the group.

**The turn that drafts ends on the review.** Its last call is a read. `create_virtual_topic`
is the first call of a later turn, once the user's own message confirms a review this
conversation already shows. A request to create or publish straight away, or to skip the
review, does not confirm one: the answer opens on *"No tool here edits a virtual topic once it
is created, so you confirm it first."*, shows the review and ends on its sentence, and
`create_virtual_topic` waits for the user's next message.

**The review** is one table with one row and these columns in this order:

| Virtual topic | Alias | Source topic | Controls | Visibility | Description |
|---|---|---|---|---|---|

A request to publish or share adds a *Gateway group* column as the last one. Each cell is
written as *Draft each argument* below gives it, mark included. A *needed* value is written
in its own cell and nowhere else. *Controls* is written as step 1's table writes it, with
`approval` among the security controls when `requireApproval` is true and each event data
control followed by its settings, as in `security: SASL credentials (proposed); event data:
content filtering ($.pier equals "east", string)`. The review's last sentence is the first
of these that applies:

- A cell reads *needed*: *"`<virtual topic>` can be created once you give the values marked
  needed."*
- The request asked to publish or share: *"Confirm to create `<virtual topic>` on `<source
  topic>` and publish it on `<gateway group>`."*
- Otherwise: *"Confirm to create `<virtual topic>` on `<source topic>`, as an unpublished
  draft."*

**A reply to the review** is one of three:

- **It confirms and changes no value**, such as *"Yes."*, *"Go ahead."* or *"Looks right."*:
  go on to the create.
- **It changes or supplies a value**, such as *"Use the alias tide-tables."*: the user has
  not seen that value in a review, so the reply confirms nothing, even when it reads as an
  order. The answer opens on *"Here is the review with that change."*, shows the review and
  ends on the review's sentence, and `create_virtual_topic` waits for the user's next
  message.
- **It declines**: say that nothing was created, and end there.

**Create.** On a reply that confirms, call `create_virtual_topic` once, with the arguments as
reviewed.

- **Created, and the review named no gateway group:** say that `<virtual topic>` is created,
  with its alias and its controls. Last sentence: *"`<virtual topic>` stays unpublished until
  you ask to publish it."*
- **Created, and the review named a gateway group:** go on in the same turn to step 3, with
  the new `id` and the reviewed group as the group the user named, then to step 4. When step
  3 finds the group unavailable, or step 4's publish is refused, say first that `<virtual
  topic>` is created and unpublished, then give that step's answer.
- **Refused:** relay what the tool said, once, and make no second call in this turn. A
  refusal that names the alias usually means another owner's virtual topic holds it, which
  no owner view shows: show the review again with the *Alias* cell *needed*. *"does not
  match any defined client authentication set"* means the organization defines no set that
  holds exactly the security controls reviewed. The answer then ends on *"Nothing is
  created: no client authentication set in Event Endpoint Management holds exactly
  `<security controls>`. An administrator can add one under **Administration**,
  **Security**, **Client authentication sets**, or you can ask for `<virtual topic>` with
  other security controls."* A create under other controls waits for the user to name them.

**Draft each argument** from the user's words and from tool results in this conversation, by
the rules below and by nothing else. A value a rule below drafts without the user's words is
a proposal: its cell ends in *(proposed)*, a mark for the reader that is no part of the
value. A value the rules below cannot
draft is *needed*: its cell reads *needed*, with what is missing.

- `sourceTopicId` is the source topic's `id`.
- `name` is the name the user gave the virtual topic, else the alias they gave, else the
  source topic's `name`. A name the request gives something else, a user, an application or
  a team, names no virtual topic. The *Virtual topic* cell reads `<name> (proposed)` unless
  the user typed a name for the virtual topic.
- `alias` is the alias the user gave, else the name they gave, else the source topic's
  `name`. The *Alias* cell reads `<alias> (proposed)` unless the user typed an alias. An
  alias a virtual topic in step 1's unfiltered `find_virtual_topics` result already holds
  is *needed*: its cell reads `needed: <alias> is taken`.
- `securityControls` holds one SASL control: `[{"type": "sasl-oauth"}]` when the user asked
  for OAuth, `[{"type": "sasl-credentials"}]` otherwise. A request for both SASL controls
  gets OAuth without SASL credentials, and this sentence under the table: *"Event Endpoint
  Management cannot combine OAuth with SASL credentials on one virtual topic, so `<virtual
  topic>` is drafted without SASL credentials."* A request for mTLS gets an `mtls` control
  in place of the SASL control, or beside it when the user asked for both. Its cell names
  the common name and the CAs, as `security: mTLS (common name inventory-client,
  organization's CAs (proposed))` does, and it is drafted by these rules:
  - `subjectCommonName` is the common name the user gave for the client certificate, which
    is no credential. With none it is *needed*: `mTLS (needed: the client certificate's
    common name)`.
  - `acceptOrgCa` is `true` for the organization's CAs and `acceptProfileCa` is `true` for
    the CAs in the user's profile, as the user asked. With no CA named, send `acceptOrgCa`
    true, a proposal. A control with neither flag true trusts no uploaded CA: send it only
    when the user asked for neither, and the cell then reads `no uploaded CA`.
  - Any other requirement the user states for the certificate, as its organization or a
    cipher suite, goes in the field the tool's schema gives it, and the cell names it too.
- `requireApproval` is `true` when the user asked for approval, as *by approval* or
  *approval only*, and `false` otherwise. Send it either way.
- `groupVisibility` holds the names the user gave as user groups, as in *"visible to the
  user group harbour-ops"*, and the *Visibility* cell names them. With none it is left out,
  the virtual topic is visible to every user with the viewer role, and the cell reads *all
  users (proposed)*. A team, a department or partners named in words, as *the dashboard
  team* or *teammates*, is no user group's name, and no tool here lists user groups:
  `groupVisibility` is left out for it too. Only a request that names one in words gets this
  sentence under the table: *"`<virtual topic>` will be visible to every user with the
  viewer role. To limit it, give the user group's name as Event Endpoint Management holds
  it: visibility cannot go from public to custom once the topic is published."*
- `description` is the text the user gave as its description, word for word, and is left
  out when they gave none: the cell then reads *none*. The team a request names, or what the
  topic is for, is no description, and this step writes none of its own.
- `dataControls` holds one entry for each event data control the user asked for, in the
  shape the tool's schema gives it, and is left out when they asked for none. The schema
  leaves these to decide:
  - **Redaction:** one entry in `redactions` for each property, its `path` the property's
    JSONPath, as `$.skipper.licence`. A hash is `SHA-256` unless the user named `SHA-512`,
    and a replacement's `type` follows how the value is written. With no property named, or with neither a hash nor a replacement, the
    *Controls* cell reads `redaction (needed: which property, and a hash or a replacement
    value)`.
  - **Quota:** the limits the user gave. With neither limit it is *needed*.
  - **Content filtering** is drafted for one property equal to one value, as *where pier is
    east*, on the property's JSONPath. Its operator's `type` follows how the value is
    written, and any value in quotes is a `string`. The value is a
    literal, or a reference to `USER_ID` or `CLIENT_ID` when the user asked to match each
    subscriber's own user ID or client ID. A request with more keeps the first equality it
    states and leaves the rest out: a second condition, a range, or a comparison other than
    equality, as *above 40*.
  - **Schema filtering:** step 1's read omits the schema, so call `find_source_topics` with
    the source topic's `id` as `id` and `includeFullContent` true, only when the user asked
    for schema filtering or enforcement.

**What the create leaves out** goes in the review, one sentence each under the table:

- **A control the source topic does not support.** Redaction and content filtering need a
  consume topic whose messages are JSON or Avro, which step 1's record says in
  `capabilities` and `encoding`; schema filtering needs a schema. Leave the control out and
  name what the source topic lacks.
- **The part of a content filter the control cannot hold**, one sentence for each: *"The
  filter on `<property>` is left out: content filtering keeps events where one
  property equals one value, and a virtual topic holds one such filter."* No EEM UI step
  adds it.

**The gateway group**, only for a request to publish or share: call `find_gateway_groups`
with no `virtualTopicId`, and count the groups in
the result. The *Gateway group* cell is the first of these that applies:

- The user named a group, and the result lists it: that group's name.
- The user named a group the result does not list: `needed: no gateway group is called
  <named group>; the result holds <group>, <group>`, naming every group in the result.
- The result holds two or more groups: `needed: one of <group>, <group>`, naming every group
  in the result.
- The result holds exactly one group: `<group> (proposed)`.
- The result holds no group: `needed: no gateway group exists`.

A cell that names several groups is the question: the answer adds none of its own, and
ends on the review's last sentence.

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

A concept question — what a virtual topic is, what a gateway group does, what archiving a
virtual topic changes — gets the part this skill's tools ground, then the **EEM product documentation**
for the concept:

- Answer the part this skill's tools ground: an instance fact the question names. A definition
  names none, so its answer starts at the next bullet.
- If a documentation tool in this session answers the concept, you may answer from that tool.
- Then say that the EEM product documentation covers the concept.

Instance facts — what exists, what state it is in, how many — come from a tool call in every
case, whatever a documentation tool says.
