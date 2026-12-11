---
name: eem-document
description: >
  Answer a topic owner's questions about the Kafka clusters and source topics they own in
  their IBM Event Endpoint Management instance, and register a cluster's topics as source
  topics, using the instance's MCP tools. One tool result does not say which of a broker's topics
  are registered, which cluster a source topic is on by name, or whether it is published;
  this skill holds the reads that do. Use when a topic owner asks what clusters or topics
  they have, what is registered from a cluster ("what is registered from tariff-kafka?"),
  which topics on a broker are not registered yet, whether a topic they own is published or
  has reached the catalog ("is tariff-changes published?"), or about a source topic by name;
  asks to connect a cluster, or to document, describe or register topics, which it drafts
  into a review the user confirms on a later turn before anything is created; or asks to
  change or delete a registered topic or a cluster, or whether a cluster is connected.
  Load it before any Event Endpoint Management tool call.
compatibility: >
  Requires the EEM MCP server registered in this session and connected to an EEM instance.
  The skill stops rather than answering without them.
metadata:
  kind: journey
  tools:
    - find_clusters
    - add_cluster
    - discover_cluster_topics
    - create_source_topics
    - find_source_topics
    - find_virtual_topics
---

# eem-document

**Instructions version: 771ee902954e**

## Preflight

The stop check below, *The tools are present*, runs before anything else in this skill. It
stops the run with its own remediation; it does not degrade into a partial answer. Run it
silently: no message, before a call or after the last one, mentions a check that passed.

**The tools are present.** This skill drives `find_clusters`, `add_cluster`,
`discover_cluster_topics`, `create_source_topics`, `find_source_topics` and
`find_virtual_topics`. Find each name this skill drives in this session's tool list before your
first EEM tool call. A client may list a tool under a longer name that puts the MCP server's
name first: the listed name then ends in the name this skill drives, character for character,
and the listed name is the one you call. A tool with another name does not stand in for a name
this skill drives, however close its purpose, and a call that answers says nothing about the
names it did not call. A call that fails says nothing about the list either: a name the list
holds is present, and its error belongs to the step that made the call or to *When the tools
are there but the instance is not*. If one is missing, stop and say:

> The Event Endpoint Management MCP server's tools are not in this session, so I can't read
> or register your Kafka clusters and source topics.
> Follow https://ibm.biz/eem-mcp-config to register the server with this client, then start a new session and ask again.

**Optional tools may be absent.** This skill has none: it drives only the tools above.

## When this skill runs

**Who asks: a topic owner.** Infer who is asking from the request, and never ask the user what
kind of user they are.

**Starts on** requests like:

- "What clusters do I have?"
- "Which topics are on prod-1?"
- "Connect our prod-3 cluster to EEM, bootstrap kafka3.local:9092."
- "Document all the topics on cluster prod-2."
- "Describe the topics on my cluster."
- "Which topics do I own on this instance?"
- "What is registered from prod-1?"
- "Tell me about orders-v1, a source topic I own."
- "Show me the schema of returns-v1, or read a few events and work it out."
- "Add a description and tags to my payments topic."

**Resumes on** requests like:

- "Which of my topics are published?" → resume at step 5 on the source topics and virtual
  topics this conversation already listed, using what the user has already said; call a
  tool again only for what is missing.
- "Is my returns topic published yet?" → resume at step 5 on the topic named, using what
  the user has already said; call a tool again only for what is missing.
- "What about prod-2?" → resume at step 2 on the cluster named, using what the user has
  already said; call a tool again only for what is missing.
- "Looks right." → resume at step 4 on the review this conversation shows, using what the
  user has already said; call a tool again only for what is missing.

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
none — these operations return nothing the request asks for, as an owner's topic list returns
no subscriptions and nothing another owner published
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
result did not return is a field you do not know: `find_source_topics` returns no
`description`, so never say a topic has none. A `find_` result is one page of at most 50
records: when its `total` is higher, read each next `page` before concluding from the list.

An answer calls the product *Event Endpoint Management*, never EEM, also where these
instructions say EEM.

**No credential enters this conversation.** Never ask for, repeat, write or store a password,
a key or a certificate, and never pass one to a tool. A credential the user typed is never
echoed, not even as what to enter where: step 6 gives the reply.

**A request about what the catalog holds is *Discover & understand*'s**: which topics it
lists, or which carry a subject, as *"What's published about payments?"*, even when source
topics you own match it. Whether a topic the user owns has reached the catalog is this
journey's, answered in step 5. When `eem-discover` is installed, *Hand off to an installed
skill* applies. When it is not, answer from `find_event_endpoints` alone, with no owner-view
call: a search that lists topics is the whole answer, and one that lists none opens the
answer on *"Searching the catalog needs the `eem-discover` skill, not this skill."* No
other request takes this paragraph: a request to subscribe makes no catalog search, and one
for a topic's connection properties opens as *Say so first* says, whatever a search
returned. Loading this skill by name changes none of
this.

**A sample a tool returned is quoted, and the schema is the one a tool returned.** A sample
message from a `find_source_topics` result goes in a code block as it came back, and no
sentence describes what is inside it: its fields, their types and its structure are a schema
written from samples, which no tool returned.

**Subscribers are yes or no, from `hasSubscriptions`.** The record's list of subscribed
applications, under `totalSubscribers` or `subscribedApplicationIds`, holds only the ones
this user can access, so it is never a count: an empty list sits beside `hasSubscriptions`
true on a topic with subscribers. Whenever an answer mentions subscribers, asked or not, it
says *"`<virtual topic>` has subscribers."* when `hasSubscriptions` is true and *"`<virtual
topic>` has no subscribers."* when it is false, with no number and no application ID; asked
how many or which, it adds that the record gives no count and no name. How many and who
they are is in the EEM UI, on the source topic's **Manage** tab. An archived virtual topic
gets neither sentence: its answer says what step 7's file says of an archived one.

**A request's four fields stay in the record.** An `approval` control's `requests` lists the
access requests on the virtual topic. Each one carries the requester's name in `owner`,
their email address in `contact`, their application in `applicationId` and their stated
purpose in `description`: personal data the owner reads in the EEM UI when they review the
request. No sentence, table or list of controls in any answer holds one of those four
values: an `approval` control is reported as `approval`.

**Asked about access requests, or to approve or deny one, the answer is a count and fixed
sentences.** A request to approve or deny one is `eem-share`'s: with that skill installed,
*Hand off to an installed skill* applies before any read here. A question about them asks
whether any are pending, who made them or why, as *"Has anyone asked for access to
berth-arrivals?"*, on a named virtual topic or on none. Read the requests first with
`find_virtual_topics`, the virtual topic's name as `name`, or no `name` and no `id` when the
user named none. Then write these sentences as they stand, in this order, and nothing else:

1. Only for a request to approve or deny: *"Approving or denying an access request needs
   the `eem-share` skill, not this skill."* It takes the place of *Say so first*'s opening.
2. The count: *"`<virtual topic>` has `<count>` pending access requests."*, one sentence for
   each virtual topic with a `pending` request, with the count in words and *request* for
   one. A named virtual topic that has none gets *"`<virtual topic>` has no pending access
   requests."* When the user named none and none has one, the sentence is *"None of your
   virtual topics has a pending access request."* An `approved` or `rejected` request is
   decided and is not counted, and a virtual topic with no `approval` control takes no
   access request.
3. *"Who asked, how to reach them and why are on each request, and you read them when you
   review it."*
4. *"**Access requests** in the Event Endpoint Management UI's navigation pane lists each
   pending request, and **View request** opens one to approve or deny it."* It takes the place of the ending *Out
   of journey* gives.

A question about something else, such as a topic in full, gives no count.

**Every ID comes from a tool result.** A cluster's `id` comes from `find_clusters`, a source
topic's from `find_source_topics` and a virtual topic's from `find_virtual_topics`, each in
this conversation. Never an ID you recall, recognise or assemble from a naming convention,
and never a name passed where an ID is asked for.

**`create_source_topics` sends only what a review already showed.** A turn whose
conversation shows no review table has nothing to send: its last call is a read and its
answer is step 3's review, whatever the request said about skipping it. A review with a
*needed* contact is not yet one to send.

**An answer ends on a statement, on the one choice the user must make, on the one field the
user must supply, or on a review's confirmation.** The only choice an answer hands back is
step 1's, between clusters: list them with what tells them apart, then ask which one, in one
sentence. Several source topics that match a
name are never a choice: each gets its answer. The only field a question asks for is step 6's, a
cluster's name or bootstrap servers when one is missing. When step 3 or step 4 shows a
review to confirm, end on its confirmation, by how many topics a yes would register. One:
*"Confirm to register `<name>` as a source topic on `<cluster>`."*, with its *Name* cell.
Several: *"Confirm the batch to register these source topics on `<cluster>`."* While a
*Contact* cell reads *needed*, the review ends instead on *"The review is ready to confirm
once you give a contact email address."* A concept answer, one no journey owns, or any
answer after a call to a documentation tool, whatever that call returned, ends on saying
that the EEM product documentation covers the concept or the procedure. Otherwise end on a
statement, and read the last paragraph you wrote, every sentence of it: a question or an
offer anywhere in it hands the turn back for a step the answer already states, so delete it.

## 1. Find the cluster

Call `find_clusters`, with the name the user typed as `name` when they named one, and with no
filter otherwise. The step is done when one result's `name` is the name the user typed,
character for character, when no name was typed and the result holds one cluster, or when
the user has picked one; then go on with that cluster's `id`.

- **Asked only what clusters they have:** the table below is the answer, with the count in a
  sentence above it, and the answer ends on it with no question.
- **No cluster named, and one result:** take it.
- **No cluster named, and several results, with a step to run on one of them:** list them in
  a table, one row each, with these columns in this order:

  | Cluster | Bootstrap servers | Owner | Maintainer groups |
  |---|---|---|---|

  *Bootstrap servers* is each `host:port` of `bootstrapServers`, *Maintainer groups* the
  `collaborators.groups`, *none* when empty. Then ask which one, as *Every answer* says, and
  make no other call until the user picks. The count goes in a sentence above the table.
- **The name the user typed is not in the result:** call `find_clusters` again with no
  filter, and say which clusters this user can see, by name. A cluster is listed when the
  user owns it or maintains it, so one they can see may still be another owner's.
- **The user asked to connect a cluster that is in the result:** it is registered already.
  Say so, with its bootstrap servers, and nothing about whether it is connected. Make no
  `add_cluster` call, and end on this statement, which belongs to a registered cluster
  alone: *"The owner of `<cluster>` sees which topics are on it and registers them; a
  maintainer cannot."*

The result carries no connection or validation state: whether the gateways reach a cluster
is shown in the EEM UI, on **Manage > Clusters**, in the **Gateway visibility** column. Asked whether
a cluster is connected, open on this sentence, name that page, and end there: *"The tools here
do not return whether `<cluster>` is connected; a `find_clusters` result says only that it is
registered."*

## 2. Discover the cluster's topics

Call `discover_cluster_topics` once step 1's result is in this conversation, with `clusterId`
copied from that result's `id`. A cluster's name is not its `id`, so this call never goes out
in the same batch as `find_clusters`. Its `topics` are the names on the broker, read live,
with no partitions and no mark of which are registered. Then call
`find_source_topics` with no filter, keep the results whose `clusterId` is this cluster's
`id`, and match each result's `topic.name` against the discovered names. The step is done
when every discovered name is marked registered, with the source topic's `name`, or
unregistered.

A question about what is registered from a
cluster, as in *"What is registered from tariff-kafka?"*, is about source topics: step 5
answers it, with no discovery.

Add `includeInternalTopics: true` only when the user asks for internal topics, Kafka's own
topics, whose names begin with `_`. That answer is about the `_` names alone: the table below
holds only those rows, and a result with none means the discovery returned none, which the
answer says in place of the table.

Asked which topics are on a cluster, answer with a table, one row per discovered name, with
these columns in this order:

| Kafka topic | Registered as | Capability |
|---|---|---|

*Registered as* is the source topic's `name`, *not registered* otherwise; *Capability* its
one `capabilities` entry, blank when not registered. A pattern or prefix the user gave, such as `tariff.*` or *the tariff topics*,
keeps only the rows whose name it matches; the marks still come from the unfiltered
`find_source_topics` read. A count of registered or unregistered topics counts this table's
rows, never `find_source_topics`' `total`, which spans every cluster. Two clusters can point
at the same broker, so a second cluster's discovery can return the same names with different
marks.

Asked why a topic is missing from EEM, the same two reads answer it, and the name is in one
of three places:

- **In the discovery and not registered:** it is on the cluster and not yet a source topic.
  End on *"Registering it as a source topic is the next step, when you ask for it."*
- **Registered under another source topic name:** name that source topic, and end there.
- **Not in the discovery:** this cluster's broker has no topic of that name. Say so, and end
  there.

Asked why several are missing, name each unregistered discovered name, even when an earlier
table shows them. None of these answers drafts anything.

**Only a cluster's owner reads its broker.** `discover_cluster_topics` can answer `No
existing cluster found for the provided clusterID: <id>`. Compare the `<id>` in that text
with the `id` step 1's result gave the cluster:

- **They differ,** as when the text quotes the cluster's name: the call sent the wrong value.
  Send it again with step 1's `id`, and say nothing about who owns the cluster.
- **They are the same:** the cluster is registered, and this user maintains it without
  owning it. Say that the cluster is registered, that only its owner, named from step 1's
  `owner`, discovers its topics and registers topics on it, and end on that statement, with
  nothing drafted.

**A discovery the broker does not answer.** When the cluster's broker does not answer,
`discover_cluster_topics` returns one of two texts: the broker's own message, such as *"All
defined bootstrap servers are either invalid or could not be connected to"*, or the one
sentence with a reference id that *When the tools are there but the instance is not* quotes.
The answer is then this, with the text that arrived quoted word for word, its reference id
included when it carries one, for the administrator:

> Discovering the topics on `<cluster>` failed with this error: `<error text>`
> The cluster's state is in the Event Endpoint Management UI, on **Manage > Clusters**, in the
> **Gateway visibility** column.

The quoted text is the whole cause the answer gives: a broker that is down, a host that does
not resolve, a certificate or a credential is a cause only when the text names it. An error
of another kind, such as `Forbidden`, is relayed as it came and ends there.

## 3. Draft and review

**This step's output is the review, and the turn ends on it.** The description, tags,
capability and encoding in the review are your draft, which the user has not seen, and no
tool edits a source topic once it is created: the review is where the user changes them. So
after step 2's reads, every call left in this turn is a read, and the next thing you write is
the answer. When the request asks to skip the review or to create straight away, the answer
opens on *"No tool edits a source topic once it is created, so you confirm the review
first."* and then shows the review like any other.

This step runs when the user asks to register, document or add topics. It also runs when a
hand-off brings a Kafka topic to register on the way to a publish: that topic is the one to
register, and the cluster the hand-off named is the cluster step 1 takes.

Take the topics to register: the ones the user named, or, asked to document a cluster, every
unregistered name from step 2, narrowed by any pattern the user gave. For each, check it
against step 2's two lists:

- **Not on the broker:** say so, put it in no row and in no call, and draft the other topics.
- **Already registered:** name the source topic it is registered as and its capability, and
  draft nothing for it. A topic registered for one capability can be registered again for
  the other; say that it can, and draft that second registration only when the user named
  the missing side in so many words: a request that names no side, such as *"register
  tolls"*, is answered by the existing registration.
- **A source topic name already held**, on any cluster: compare every `name` you are about to
  draft, the user's and your own, with the `name`s in step 2's unfiltered
  `find_source_topics` result, the whole owner view, with no further call. A drafted `name`
  equal to one of them, character for character, is taken, and `create_source_topics` would
  skip it without saying why: say so, name the holder and its cluster, and propose the Kafka
  topic name in its place, or `<Kafka topic name>-<cluster name>` when that is held too.
  When the holder's `clusterId` is not the requested cluster's `id`, call
  `find_clusters` with no filter first and take the cluster's `name` from that result. A
  name another user holds is in no owner view, so it surfaces only as step 4's conflict.

Draft each remaining topic from two sources, in this order: what the user said, then the
words of the topic's name, and nothing else.

- `name` is copied from the Kafka topic name, character for character, unless the user gave
  one, so `claims.settled` stays `claims.settled`. The source topics step 2's
  read returned carry names their owners chose, often with a suffix such as `-v1`: those
  names are theirs, and a new row follows none of them. Check each row before showing the
  review: where the user did not rename, its *Name* and *Kafka topic* cells hold the same
  string. `topic.name` is the Kafka topic name; `clusterId` is the cluster's `id`.
- `description` is the user's own sentence about the topic when they gave one. Otherwise it
  is one sentence made of the words in the topic's name and of nothing else, so
  `claims.settled` gives *"Settled claims."* A name that says nothing, such as
  `test1` or `tmp`, gets an empty description, marked for the user to fill.
- `tags` are the words of the Kafka topic name, split at `.`, `-` and `_`, lower-case, and
  any tag the user gave.
- `capabilities` is `["consume"]` unless the user said the topic is produced to.
- `schema` and `encoding` are decided together, row by row. A schema belongs to the one
  topic the user pasted it for, by name. A format said over several topics, as *"as Avro"*,
  gives no other row a schema. For each row, take the first line that fits:

  | The user, for this topic | `encoding` | `schema` | Under the table |
  |---|---|---|---|
  | pasted an Avro schema, a record with `fields` | `avro/json`, or `avro/binary` when they said the events are binary | `type` `avro`, `content` the text as pasted | *"`<name>` carries the schema you pasted."* |
  | named Avro and pasted no schema for it | `application/json` | none | *"`<name>` is drafted as `application/json`: Avro needs a schema, which you can paste."* |
  | pasted a JSON schema | `application/json` | `type` `json`, `content` the text as pasted | *"`<name>` carries the schema you pasted."* |
  | named `text/plain`, `application/octet-stream` or `unknown`, by its value or in plain words (*plain text*; *raw bytes*, or *binary* with no Avro; *unknown*) | that value | none | nothing |
  | named an encoding that is none of these | `application/json` | none | one sentence naming the encoding they gave |
  | said nothing about it | `application/json` | none | nothing |

  The review's *Encoding* cell shows the `encoding` drafted, and its *Schema* cell reads
  *pasted* for a row with a schema and *none* for one without.
- `sampleMessages`: decide each sample the user supplied before drafting any row, field by
  field. A field is personal data when its name or its value identifies or locates a person:
  a person's name, an email address, a postal address, a phone number, an identifier of a
  person. A field you are unsure of counts as personal data. One such field decides the
  sample:
  - **Any field is personal data:** the sample goes in no row and in no call, whatever else
    it holds. Under the table: *"`<name>`'s sample is left out: `<field>` reads as personal
    data."*, with the field's name.
  - **No field is:** pass the sample as one string. Under the table: *"`<name>` carries the
    sample you pasted."*

  Every message of this turn calls it *the sample you pasted* and shows none of it: no value
  and no copy of the sample, in a progress message, above the table or under it.
- `contact` is the email address the user gave as the contact, as typed, on its row or,
  given for the request, on every row. An address inside a sample or a schema is data. With
  none, the cell reads *needed*, and *needed: an email address* for a contact that is no
  address, as a team's name or *me*.

Show one review, a table with one row per topic and these columns in this order:

| Name | Kafka topic | Description | Tags | Capability | Encoding | Schema | Contact |
|---|---|---|---|---|---|---|---|

Under the table, write the sentences the bullets above give, a row at a time, and name the empty descriptions.
When any description or tag is drafted from a topic name, write once: *"Descriptions and tags
without your words are drafted from the topic names; change any of them in your reply."* Then
end as *Every answer* says a review ends. A reply may edit the review, and one that gives
the contact does: apply the edit, and when it changes a row's content, show the changed
rows again; a reply that only drops rows and confirms goes to step
4.

## 4. Create the topics

`create_source_topics` has one precondition: an earlier message of yours in this conversation
shows a review table with a contact in every row, and the user's latest message confirms
it, with a plain yes or a reply
that only drops rows. Find that table before the call. When this conversation holds none,
the turn is step 3's: it shows the review and makes no write. When it does, call
`create_source_topics` once, with every reviewed row in `topics`, as reviewed:
`contact` is the row's *Contact* cell, `sampleMessages` holds only the samples the review
names as carried, and an encoding is the one the review showed. The step is done when the call returns a result, and one call is all
this turn makes: a row the server rejects goes back to the review, never into a second call
the user has not seen.

- **Success:** report `createdSourceTopics` by name, and `skippedSourceTopics` by name. A
  skipped name is a source topic name this user already owns or edits, so say that it was
  left as it is. What follows depends on what the user asked for, and belongs to this
  report alone: a review ends on its confirmation, with none of these sentences.
  - A message of this conversation asked to publish or share a topic this call registered or
    skipped, and `eem-share` is installed. The ask counts wherever it was made: under the
    skill that handed off to this one, before a later message, or as the stated purpose of
    the registration. The report ends there and *Hand off to an installed skill* takes
    over, its sentence naming that topic.
  - No message asked to publish or share it: end on *"A newly registered topic stays out of
    the catalog until you ask to publish it."*
  - A message asked, and `eem-share` is not installed: end on *"Publishing `<topic>` needs
    the `eem-share` skill, which this session does not have: install it, then ask to
    publish it."*
- **A validation error,** `Source topic: <uuid>, invalid: …`: nothing was created, since the
  call creates all of its topics or none. The UUID is one the server minted and no result
  holds, so find the row from the rule the message states. *A source topic named `<name>`
  already exists* is the row drafted with that `name`: another user holds the name, which is
  why no owner view showed it. *avro when no schema is present* is the row drafted as Avro
  without a schema. Name the row and what the message says, show it corrected in a new
  review, with another name proposed for a held one, and end on that review's confirmation.

## 5. The estate view

Asked what they own, or which of their topics are published, the answer is the table below,
and each column names the read it needs: *Source topic* and *Kafka topic* come from
`find_source_topics`, *Cluster* from `find_clusters`, *Virtual topics* and *State* from
`find_virtual_topics`. Call all three with no filter before writing anything, a progress
message included, even when a call sent beside this skill's load already returned source
topics or virtual topics: that result fills only its own columns. The step is done when
every source topic has its cluster's `name`, its virtual topics and their states. A table
with a cluster's ID in *Cluster*, or with no *State* column, is not done: make the read it
lacks.

**The join.** `find_virtual_topics` takes no filter by source topic, and its `name` matches
the virtual topic's own name. Read it with no filter, every page, and keep the items
whose `sourceTopicId` is the source topic's `id`; each source topic's `clusterId` is a
cluster's `id`. The steps below call this *the join*. Each of the three reads is an owner
view: it returns what the caller owns or collaborates on, so an empty result means this user
owns none, never that the instance holds none.

A source topic's publication state is its virtual topics' states, each one of `published`,
`unpublished` and `archived`, and a source topic with no virtual topic has none. A virtual
topic's state is its record's `state` when the record has one; a record without `state`
gives it in the `catalogs` entry whose `id` is `eem-catalog`, and with no such entry the
virtual topic is unpublished. Any other `catalogs` entry is that catalog's state, not the
virtual topic's.

**What the user owns** is a table, one row per source topic, with these columns in this order:

| Source topic | Kafka topic | Cluster | Virtual topics | State |
|---|---|---|---|---|

*Cluster* is the cluster's `name`; *Virtual topics* each virtual topic's `alias`; *State*
each one's state in the same order, *none* when there is no virtual topic. Asked which are
published, answer from the same join: the topics with a `published` virtual topic, then the
topics with none or only `unpublished` ones, and `archived` as its own state.

**What is registered from one cluster,** as in *"What is registered from tariff-kafka?"*: the
same three reads and the same table, kept to the rows whose `clusterId` is that cluster's
`id`, with the count of rows in a sentence above it.

**One topic by name,** as in *"Is my returns topic published yet?"*: two calls,
`find_source_topics` with the name as `name` and `find_virtual_topics` with no filter;
`find_clusters` only when the answer shows a cluster. The first result holds every source
topic whose name contains the string: the one whose `name` is the string, character for
character, is the topic; when none is, as *claims* against `claims-v1`, every result is a
candidate, reported each under its `id`; when there is one candidate, it is the topic. Two
results whose names differ only by case are two topics: report both, each under its `id`.
Then its virtual topics from the join, each with its alias, state and gateway groups. No
virtual topic means no virtual topic publishes it yet, so it is not in the catalog: end
on *"`<source topic>` stays out of the catalog until you ask to publish it."*

**One topic in full,** as in *"Tell me about orders-v1"* or *"Show me the schema of
returns-v1"*: `find_source_topics` with `name` and `includeFullContent: true`,
`find_clusters` for the cluster's name, and the unfiltered `find_virtual_topics` read. When
no source topic has the name, look for it in the `find_virtual_topics` result: a virtual
topic whose `name` or `alias` is the typed name is the topic the user means. Say that the name is a virtual topic of `<source
topic>`, and read that source topic with `find_source_topics`, the virtual topic's
`sourceTopicId` as `id` and `includeFullContent: true`. When neither read holds the name, say that this user owns no topic by that name, which
leaves open a topic another owner holds. The topic reads as headed prose: name, Kafka topic, cluster, capability, encoding, contact, tags, then the schema in a
code block and the sample messages in another, then its virtual topics as a table with these
columns in this order:

| Virtual topic | Alias | Controls | State | Gateway groups | Description |
|---|---|---|---|---|---|

*Controls* names the virtual topic's controls in the product's two groups, security first,
as in `security: approval, SASL credentials; event data: quota, redaction`, with a group
that has no controls left out. The security controls are `approval`, `OAuth`, `mTLS` and
`SASL credentials`, for the types `approval`, `sasl-oauth`, `mtls` and `sasl-credentials`;
the event data controls are `redaction`, `schema filtering`, `content filtering`, `quota`
and `schema enforcement`, the name a `schema-filtering` control takes on a produce topic.
*Description* is the virtual topic's own `description`, blank when the record carries none.
The owner view never carries the source
topic's `description`, so the answer carries this sentence, word for word, and makes no
catalog call to fetch the record it names: *"The owner view does not return the
description; it is readable in the Event Endpoint Management UI and on the catalog record of a
published or archived topic."* A topic with no `schema` shows its samples in their code block, and the
answer says *"No schema is published for this topic."* When the user asked to read events or
to work a schema out, it adds *"No tool reads events from the broker."*

## 6. Register a cluster

Asked to connect or add a cluster that step 1 did not find, call `add_cluster` with the name
and each bootstrap server split into `host` and `port`: `kafka-1.internal:9092` is
`{host: "kafka-1.internal", port: 9092}`, with the port a number, and a comma-separated list
gives one entry per server. The tool adds nothing: its result is a link to the EEM UI's Add
cluster wizard with those fields filled in, and the answer gives it.

Say that the cluster has not been added yet, that the user finishes it in the UI, where the
credentials are entered, where an untrusted certificate is accepted and where a connection
check can be skipped for a broker the Event Manager cannot reach, and that a topic on the
cluster cannot be published until the cluster passes the gateways' validation. End on that
validation sentence: a later turn confirms the cluster with `find_clusters`, and the answer
does not offer that check. The reply to a pasted username or password is one statement and
no call, naming neither value: *"Those go into the wizard's Credentials section, not here; I
have not kept them."*

**A name another user's cluster holds**, which step 1 could not list, is refused: *"A
cluster named '`<name>`' already exists"*. Give no link and make no other call: say that a
cluster called `<name>` exists that this user cannot see, and end on *"To add yours, ask
again with another name."*

Without the cluster's name or its bootstrap servers, the call cannot be made: ask for
whichever is missing, in one sentence, and end there.

## 7. Hand-offs to the EEM UI

None of the tools this skill drives changes a registered source topic's description, changes
or deletes a cluster, or deletes a source topic; this
skill has no step for a tool in the session that does one of these, such as an
`update_cluster`. Each of these requests is answered by saying where in the EEM UI it is
done, and what the UI needs first.

- **Describing or editing a registered topic**, its description or tags, as in *"Add a
  description and tags to my payments topic"*: the answer's first sentence, before any list
  or table, is *"No tool here updates a source topic's description or tags."* Then the path:
  **Manage > Topics**, the topic, the **Information** tab, **Edit information**. Find the
  topic with `find_source_topics` and its `name` alone, with no `includeFullContent`, so the
  answer can give its `id` beside its name. When the result holds several topics for the name, as `invoices` can
  return `invoices-v1` and `Invoices-v1`, the answer covers every one of them, since none is the user's to pick: each gets its `id`, its cluster's name from `find_clusters`, its path
  and its own text. Write the description the user asked for as text they can paste, from
  their words and the topic's name and tags. The answer's last sentence is *"The pasted
  text replaces whatever the topic holds now, which the owner view does not show."*
- **Changing a cluster**, its servers, credentials or maintainers: **Manage > Clusters**, the
  edit icon, the **Edit cluster** window's Server, Credentials and Maintainers sections.
- **Changing a registered topic's schema or encoding, deleting a source topic, deleting a
  cluster:** each is answered from a file of this skill, `references/lifecycle.md`, by the
  state and subscribers of each virtual topic. Read it before you answer, by its absolute
  path, the directory this skill was loaded from joined with that path: a file read refuses
  a relative one.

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

A concept question — what a source topic is, what registering a cluster changes, what a
topic's encoding means — gets the part this skill's tools ground, then the **EEM product
documentation** for the concept:

- Answer the part this skill's tools ground: an instance fact the question names. A definition
  names none, so its answer starts at the next bullet.
- If a documentation tool in this session answers the concept, you may answer from that tool.
- Then say that the EEM product documentation covers the concept.

Instance facts — what exists, what state it is in, how many — come from a tool call in every
case, whatever a documentation tool says.
