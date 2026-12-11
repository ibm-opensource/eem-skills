---
name: eem-signup
description: >
  Subscribe one of the user's applications to a topic in their own IBM Event Endpoint
  Management instance, or create the application to subscribe with, using the instance's MCP tools.
  Use when an application developer asks to subscribe to a topic, sign up for it, get access
  to it, or consume from or send events to it ("subscribe my billing app to tariff-changes",
  "get me access to tariff-changes"); asks which of their applications can subscribe to a
  topic, or what subscribing to it takes; asks for a new application to subscribe, which it
  shows with its subscription in a review the user confirms on a later turn before anything
  is created; asks to request access to a topic that needs approval, which it sends after a
  review they confirm first; or asks about an access request they made.
  Load it before any Event Endpoint Management tool call.
compatibility: >
  Requires the EEM MCP server registered in this session and connected to an EEM instance.
  The skill stops rather than answering without them.
metadata:
  kind: journey
  tools:
    - find_event_endpoints
    - find_applications
    - subscribe_to_virtual_topic
    - create_application
    - request_access_to_virtual_topic
---

# eem-signup

**Instructions version: a375fd38304c**

## Preflight

The stop check below, *The tools are present*, runs before anything else in this skill. It
stops the run with its own remediation; it does not degrade into a partial answer. Run it
silently: no message, before a call or after the last one, mentions a check that passed.

**The tools are present.** This skill drives `find_event_endpoints`, `find_applications`,
`subscribe_to_virtual_topic`, `create_application` and `request_access_to_virtual_topic`.
Find each name this skill drives in this
session's tool list before your
first EEM tool call. A client may list a tool under a longer name that puts the MCP server's
name first: the listed name then ends in the name this skill drives, character for character,
and the listed name is the one you call. A tool with another name does not stand in for a name
this skill drives, however close its purpose, and a call that answers says nothing about the
names it did not call. A call that fails says nothing about the list either: a name the list
holds is present, and its error belongs to the step that made the call or to *When the tools
are there but the instance is not*. If one is missing, stop and say:

> The Event Endpoint Management MCP server's tools are not in this session, so I can't
> subscribe your applications to topics in your catalog.
> Follow https://ibm.biz/eem-mcp-config to register the server with this client, then start a new session and ask again.

**Optional tools may be absent.** This skill has none: it drives only the tools above.

## When this skill runs

**Who asks: an application developer looking for topics to consume from or produce to.** Infer
who is asking from the request, and never ask the user what kind of user they are.

**Starts on** requests like:

- "Subscribe me to sensor-readings-v1."
- "Sign me up for sensor-readings-v1."
- "Get me access to sensor-readings-v1."
- "I want to consume sensor-readings-v1 from my app order-dashboard."
- "I need to send events to shipments-v2."
- "What do I need to subscribe to orders-v1?"

**Resumes on** requests like:

- "Any news on my access request for chargebacks-v1?" → resume at step 2 on the topic named,
  reading its `approval` control's `requests`, using what the user has already said; call a
  tool again only for what is missing.
- "Why was my request for loyalty-points-v1 refused?" → resume at step 2 on the topic named, reading
  the rejected request as the `rejected` bullet there says, using what the user has already
  said; call a tool again only for what is missing.
- "Any news on my access request?" → resume at step 2 on every topic a browse of the catalog
  returns with an `approval` control, reading each one's `requests`, using what the user has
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
not have: install it, then ask again."* A write the user did not ask for, such as publishing a
draft so that the user can subscribe to it, is the owning journey's step as well: make no call
for it here.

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
none — these operations return nothing the request asks for, as a subscribe returns no client
code and an application read returns no subscriptions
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
result did not return is a field you do not know. A `find_` result is one page of at most
50 records: when its `total` is higher, read each next `page` before concluding from the list.

An answer calls the product *Event Endpoint Management*, never EEM, also where these
instructions say EEM.

**No credential enters this conversation.** Never ask for, repeat, write or store a password,
a key or a certificate. The EEM UI is where a user sees their application's credentials. A new
credential comes only with a new application, through step 3's review. An OAuth subject and a
certificate's subject common name identify a client and hold no secret, so step 3 asks the
user for the one the virtual topic's security control calls for. The connection properties
step 4 saves hold placeholders and the gateway's public CA certificate, so the file is written
as it came back.

**`create_application` and `request_access_to_virtual_topic` send only what a review already
showed.** Each call copies its values from a review table in an earlier message of this
conversation, one with a value in every cell, and the user's latest message is the yes to
that table. A turn with no such table has nothing to copy: its calls are reads and its answer
is the review, step 3's or step 5's, whatever the request names and whatever it says about
creating or sending at once.

**Every ID comes from a tool result, and stays in the calls.** The virtual topic's `id` comes
from a `find_event_endpoints` result. The application's ID comes from a `find_applications`
result or, for an application step 3 created, from the `create_application` result. Never an
ID you recall, recognise or assemble from a naming convention, and never a name passed where
an ID is asked for. The answer names an application by its `name` and a virtual topic by its
`alias`, also when it relays an error whose text embeds their IDs. Write each name in
backticks, as plain text: a name is not an address, so it is no link's target, and neither is
an ID. Two answers show an ID: step 1's two topics whose names differ only by case, which
nothing else tells apart, and the link to a new application's credentials, given exactly as
the `create_application` result returned it.

**A subscription the user already has is *Manage my estate*'s.** Whether it still exists, why it
stopped receiving events, and removing it all need a read of the subscription, which no tool
here makes: say that the EEM UI shows whether it still exists, as *Out of journey* says. Causes come only from a tool result in this conversation, and none here
reports one, so the answer says that no tool here shows why and lists no possible causes.

**How an answer ends.** An answer ends on a statement, on the one choice the user must make,
or on a step's fixed question. Seven questions are fixed, each written word for word where its
step gives it: step 3's question for the topic a new application subscribes to, its question
for the values a new application still lacks, its confirmation of its review, step 4's offer
to save the connection properties, its offer to review a new application, step 5's question
for the values a request still lacks, and its confirmation of its review. When the
next step needs the user to pick on a request to subscribe (in step 1, between two topics
whose names differ only by case, or between the names that hold a typed name no topic
matches; between virtual topics in step 2; or between applications in step 3, for a request
too), end on that
choice: list the options with what tells them apart, then ask which one, in one sentence.
A concept answer, one no journey owns, or any answer after a call to a documentation tool,
whatever that call returned, ends on the sentence *"The Event Endpoint Management product documentation covers
`<the concept or procedure, in the user's words>`."* An answer that opens as *Say so first* says
ends instead as *Out of journey* says. Every other answer
ends on a statement. Then read the last paragraph
you wrote, every sentence of it. A fixed question stays, as the last sentence. Any other
question or offer in it, such as *"Would you like me to check your other applications?"*, hands
the turn back for a step the answer already states, so delete it.

## 1. Find the topic

**Start this step from the request, not from a result.** A call can go out beside the load of
this skill, before you have read this step, and its result is then already in this
conversation. That result does not decide the step. Read the request first: when it is one of
the four below, give the answer its paragraph gives, whatever the result holds; when it is
not, make this step's own call, the typed name as `search`, whatever the earlier call returned.

Three requests are another journey's, and this step answers them in place of the steps below.
Which answer each gets depends on whether the owning journey's skill is installed, as *Hand off
to an installed skill* tests it. When it is, as it can be for the second and third requests,
write that hand-off's sentence and load the skill: make no call here, and give no quoted
answer. The quoted answers below are for a session where it is not installed.

- **Client code or connection configuration alone**, as in *"Generate a Java consumer for
  tariff-changes."*: make no call, and answer with two sentences, the request in the user's
  words: *"Generating a Java consumer for `tariff-changes` needs the Event Endpoint Management
  UI, not this skill.
  Its catalog shows each topic's server addresses and certificate under **Selected virtual
  topic server URLs**, and sample client code under **Code accelerator**."* Those two
  sentences are the whole answer: the user asked for no
  subscription, so it offers none. A request that also asks to subscribe, as in *"Subscribe me
  to tariff-changes and generate a Java consumer."*, or says what the subscription is for, is
  a request to subscribe: the steps run, and step 4's *Success* gives the sentences for the
  client code or configuration the request also asked for. A request to save or show the connection
  properties of a subscription made in this conversation is not this case either: step 4's
  *The save* answers it.
- **The user's own cluster or the topics they own**, as in *"What topics are on my
  cluster?"*: the catalog does not show which topics are theirs, so make no catalog call for
  it, and answer with two sentences: *"Listing the topics on your cluster needs the
  `eem-document` skill, not this skill. That skill reads the topics on your cluster and
  drafts their descriptions."*
- **A question about which topics carry some events**, with no topic named and no request to
  subscribe, as in *"Which topics carry tariff events?"*: `search` takes one term and does not
  split a phrase, so search with the one word that names the events, `tariff` here, and report
  the topics the result lists. When the one-word search lists none and
  `eem-discover` is installed, *Hand off to an installed skill* applies. When it is not,
  answer with two sentences, the request in the user's words: *"Finding topics by the events
  they carry needs the `eem-discover` skill, not this skill. That skill searches the catalog
  with other terms and reads each topic's description."* A request to
  subscribe, as in *"Subscribe me to tariff-archive."* or *"Subscribe me to the first one."*,
  and a question about an access request are not this case: the steps and the resumes above
  answer them.

The fourth is this journey's: **a new application with no topic to subscribe it to**, as in
*"Create an application called depot-monitor."* It gives no name to search for, so make no
catalog call: step 3's *A new application* asks for the topic.

Call `find_event_endpoints` with the name the user typed as its `search`, exactly as typed.
Pass a `capability` only when the user says which: `consume` when they want to read events,
`produce` when they want to send them. "Subscribe me", "sign me up" and "get me access" say
neither, so pass none: a filter they did not ask for hides a topic offered the other way.

The step is done when one result's `name`, or one of its virtual topics' `alias` or `name`, is
the name the user typed, character for character and case included, and, when the user said
which way they want the events, its `capabilities` holds `consume` for reading them or `produce`
for sending them. Read `capabilities` whichever call found the result: a search with no
capability returns topics offered either way. Then go to step 2 with that result. A name that
only holds the typed name is no match, as `tariff-archive-eu` is not `tariff-archive`: the
user may mean another topic, and step 2 would pick a virtual topic of one they never named.
The first ending of *No exact match* below asks them.

**An empty result is not a no-match when its call passed a `capability`**, the one the user
asked for included: it hides a topic offered the other way. Pass the same string as `search`
next, with no `capability`.

Until that `search` result is back, a message you write names only the read, as *"Searching
the catalog for `tariff-archive`."*, and the next thing you do is that call. The last two
bullets below have one precondition: a call in this conversation passed the typed name as
`search`, with no `capability`. Find that call before you write either bullet's sentence. When
this conversation holds none, make it now.

- **Two results whose names differ only by case are two topics.** Report both, each under its
  ID, and ask which one, as *Every answer* says. Subscribe neither.
- **No exact match in that `search` result.** Say what this user can see: *"I can't see it:
  the catalog shows you no topic called `tariff-archive`."* Subscribe nothing, and end one of
  two ways:
  - **A result's `name`, or one of its virtual topics' `alias` or `name`, holds the typed
    name**, as `tariff-archive-eu` holds `tariff-archive`: the user can settle this
    themselves. List those names, each as a topic or a virtual topic, and ask which one they
    meant, as *Every answer* says; with one name, ask whether they meant it. A result that
    only mentions the typed name in a description is not one of them.
  - **No name holds it:** the catalog leaves out an unpublished topic, and one published only
    to groups this user is not in, so the topic can exist and be invisible to them. Say so,
    and end on who can settle it: the topic owner or the EEM administrator.
- **That `search` result offers only the other capability.** The user asked to consume from a
  topic offered for producing, or the reverse. A subscription to it would give the application
  the capability the user did not ask for, so the turn ends here: say which capability the
  topic offers, and subscribe nothing.

## 2. Read the virtual topics and their controls

Read the virtual topics from step 1's result, each with its `id`, `alias` and controls: this
step makes no catalog call. When the source topic's name matched, the result holds every virtual topic
visible to this user. When a virtual topic's `alias` or `name` matched, it holds only the ones
that matched: that is the virtual topic the user asked for, so take it alone.

The branches below answer a request to subscribe. A request that asks only what subscribing
takes is answered by *Asked only what subscribing takes*, at the end of this step. One for
client code or connection configuration alone gets step 1's two-sentence answer, also when a
read has already run.

**`allowSubscriptions: false`:** the virtual topic takes no new subscriptions. The catalog lists
an archived virtual topic too, and `subscribe_to_virtual_topic` refuses one. Say that it takes no new
subscriptions and give the owner contact the result carries, as in *"`refunds-archived` takes
no new subscriptions. Its owner's contact is `<contact>`."* Subscribe nothing, and leave it out of
the branches below.

**One virtual topic with no `approval` control:** go to step 3 with its `id`. A request for a
new application goes to step 3's *A new application*, and to no other part of that step.

**Several virtual topics:** they can carry different events, since redaction, filtering and
quotas are set per virtual topic, so which one to subscribe to is the user's choice. List them in a table, one row each, with these columns in this order:

| Virtual topic | Alias | Controls | Description |
|---|---|---|---|

*Controls* holds the security controls first and the event data controls second, as in
`security: mTLS, approval (pending); event data: quota`. An `approval` control always shows the
user's request status in brackets: `approval (you have not asked)` when its `requests` is absent
or empty, `approval (pending)`, `approval (rejected)`, or the status as it came back.

Under the table, say what differs between them, each difference by the control or description
that makes it, as in *"`tariff-public` redacts `accountId`"*. What a control's absence implies
about the events, such as a virtual topic carrying unredacted fields, is not in the result:
leave it unsaid. On a request to subscribe, ask which one, as *Every answer* says; on a
question about what subscribing takes, go on to *Asked only what subscribing takes*. Subscribe
nothing.

**An `approval` control:** access is requested, and the topic owner decides. Never call
`subscribe_to_virtual_topic` for this virtual topic. Read its `requests`, which EEM filters to the
caller's own. A request names its application only by `applicationId`: call `find_applications`
with that ID as `id`, and name the application by the `name` it returns. The answer about a
request holds its status, the owner's `outcome` when there is one, and the owner's contact, and
nothing more:

- **Absent or empty:** the user has not asked. A request to subscribe or to request access
  goes to step 3 for its application, then to step 5. A question, about a request or about
  whom to ask, gets no further call: say that the user has not requested access, and that
  the owner, whose contact the result carries, reads each request's justification and
  decides. End on *"A request is sent when you ask for one, after a review you confirm."*
- **`pending`:** the request is with the owner, whose contact the result carries.
- **`approved`:** the owner approved it, and the approval subscribed the request's application
  to this virtual topic. Say that the application is subscribed, by the `name` that lookup
  returned and the virtual topic's alias, and end on that statement. No `subscribe_to_virtual_topic`
  call ran, so no result here carries connection properties, and step 4's offer to save them
  does not apply.
- **`rejected`:** the owner refused it. Report the owner's `outcome` text as it came back.
  When there is none, which is the usual case, say that EEM recorded no reason and that the
  owner, whose contact the result carries, can say why. Invent no reason. Only a request
  to ask again goes on: to step 3 with the rejected request's application, unless the user
  named another, then to step 5.
- **Any other status:** report it as it came back.

A report of a request is the whole answer and ends on its statement, unless the user named
another application than the request's: step 3 takes that one.

**Asked only what subscribing takes**, as in *"What do I need to subscribe to
tariff-changes?"*: report each virtual topic's controls as facts. For each virtual topic with no `approval` control, call
`find_applications` with its `id` as `virtualTopicId`: the result is EEM's own check of which of
the user's applications can subscribe, gateway groups and existing subscriptions included,
which `credentialTypes` alone cannot settle. For one with an `approval` control, say that access
is requested from its owner. End on what the results show: the user asked what subscribing
takes, so there is no choice to ask them. Subscribe nothing.

## 3. Pick the application

A request for a new application picks no existing one, so it skips this lookup: *A new
application* below is its whole step. For any other request, call `find_applications` with the
virtual topic's `id` as `virtualTopicId`, and the application's name as `name` when the user
named one. The result holds only the user's applications that can subscribe to this virtual
topic, and the bullets below read that result and no other. A `find_applications` call that
passed no `virtualTopicId`, as one sent beside the load of this skill does, also lists
applications that cannot subscribe to this virtual topic and ones already subscribed to it:
make the filtered call whatever that one returned.

**On a virtual topic with an `approval` control, this step picks the application of an
access request**, by the same lookup. Read *step 4* below as *step 5* and *subscribe* as
*request access*; step 2's `rejected` bullet stands in for the *"Again"* paragraph.

**"Again", or any request that says the user already subscribed**, with no application named:
call `find_applications` without `virtualTopicId` as well, before any bullet below. The
filtered call leaves out an application already subscribed to this virtual topic, so the one
the user means is among those the second call returns and the first does not. When there is
one such application, go to step 4 with its `id` and let `subscribe_to_virtual_topic`'s answer say
whether it is subscribed; when there are several, ask which, as *Every answer* says. Subscribe
none of the applications the filtered call returned.

- **One application:** go to step 4 with its `id`. The user asked to subscribe, so this is not
  a choice to confirm.
- **Several applications:** list them with their `credentialTypes`, and ask which one, as *Every
  answer* says. Subscribe nothing. A reply that asks for a new application, as *"Make a new
  one."*, is answered by *A new application* below.
- **The application the user named is not in the result:** this bullet answers the request,
  and *None* below does not. `find_applications` also leaves out an application already
  subscribed to this virtual topic. Call `find_applications` with its `name` alone.
  - **That returns nothing:** say that none of the user's applications is called that, and
    subscribe nothing.
  - **It finds the application, and its `credentialTypes` hold none that the virtual topic's
    security controls call for**, as SASL credentials against an `mtls` control: the reason is
    known without a call. Give step 4's *Any other error* answer for it, which ends on that
    bullet's offer and shows no review.
  - **It finds the application otherwise:** go to step 4 with its `id`, and let
    `subscribe_to_virtual_topic`'s answer say why.
- **None, on a request that names no application:** call `find_applications` again without
  `virtualTopicId` to tell the two cases apart.
  - **The user has applications, but none can subscribe to this virtual topic.** Say so. When
    the virtual topic's security controls and the applications' `credentialTypes` show why, as
    an `mtls` control against applications holding only SASL credentials, give that reason
    alone. Otherwise say that the EEM product documentation lists what an application must
    meet to subscribe. Continue with *A new application* below, in the same answer.
  - **The user has no application.** Say that subscribing takes an application. Continue with
    *A new application* below, in the same answer.

**A new application.** This part shows one review, then creates an application with
`create_application` and subscribes it. It runs on any of these:

- The request asks for a new application, whatever else it names, as *"Subscribe a new
  application to parcel-scans."* and *"Create an application called depot-monitor, contact
  depot@example.org, and subscribe it to parcel-scans."* both do.
- The user answers *Several applications* by asking for a new one.
- A *None* bullet above continues here.
- The user says yes to step 4's offer to review a new application.

**A request that names no topic**, as *"Create an application called depot-monitor."* does,
has nothing to review yet: the credentials follow the virtual topic the application
subscribes to. Make no call, and end the turn on this question, word for word: *"Which topic
should the new application subscribe to?"* Start at step 1 with the reply, and keep a name or
a contact the request gave for the review.

**This part's output is the review, and the turn ends on it.** A request that names the
application, its contact and the topic still names neither the credentials the application
gets nor the virtual topic it subscribes to. The user has seen neither, and the review is the
one point where they can change them before the application exists. So once step 1's read has
found the virtual topic, every call left in this turn is a read, and the next thing you write
is the answer. That holds when the request gives every value, when a reply gives the last
missing one, and when the request asks to create straight away or to skip the review.

The review opens on this sentence, word for word: *"Nothing is created until you confirm the
complete review."* Under it, show a table with one row and these columns, in this order:

| Application | Contact | Credentials | Subscribes to |
|---|---|---|---|

- *Application* and *Contact* hold the application's name and its contact, each exactly as the
  user typed it in this conversation. Until the user types one, its cell reads *to give*.
  Neither has a default: the topic's name, the user's login and a topic owner's contact are
  not the user's answer.
- *Credentials* holds one credential for each security control on the virtual topic, by the
  control's type:
  - `sasl-credentials`: *SASL credentials, generated by Event Endpoint Management*.
  - `sasl-oauth`: *SASL OAuth, subject `<subject>`*, the subject the user's OAuth client
    connects with.
  - `mtls`: *mTLS, common name `<common name>`*, the subject common name of the user's client
    certificate.

  The user gives the subject and the common name: until they type one, it reads *to give* in
  the cell.
- *Subscribes to* holds the virtual topic's alias.

A description or a collaborator group the user typed goes on a line under the table, as typed.
Add none of your own.

**On a virtual topic with an `approval` control, the review holds the access request too.**
Its last column is *Requests access to*, and a line under the table gives the
*Justification*, as step 5 drafts it or *to give*, which the first question below then
names last, as *justification*. *Contact* serves both writes. The second question is
*"Shall I create `<name>` and request access to `<alias>` for it?"*, and after the create
its yes goes on to step 5's *The call*.

End the review on one of two questions, word for word, as its last sentence:

- **A cell reads *to give*:** *"What `<values>` should the new application have?"*, where
  `<values>` lists the missing ones in the table's order under these names: *name*, *contact*,
  *OAuth subject*, *certificate common name*, as in *"What name and contact should the new
  application have?"*
- **Every cell holds a value:** *"Shall I create `<name>` and subscribe it to `<alias>`?"*

The user's reply decides the next turn:

- **It gives or changes a value:** apply it, and show the review again, from its opening
  sentence to the question that now fits.
- **It answers *"Shall I create `<name>` and subscribe it to `<alias>`?"* with a yes, and
  changes nothing**, as *"Yes."* and *"Go ahead."* do: that is the yes.
- **It declines:** say in one sentence that nothing was created, and end there.

**The create.** `create_application` has one precondition: an earlier message of yours in
this conversation shows the review table with a value in every cell, and the user's latest
message is the yes to it. Find that table before the call. When this conversation holds none,
this turn's answer is the review, and the turn makes no write. When it does, call
`create_application` with the values that table shows and nothing else: `name`, `contact`,
and `credentials` with one entry for each credential in the review, `SASL` as
`{"type": "sasl-credentials"}` or `{"type": "sasl-oauth", "subject": "<subject>"}`, and
`MTLS` as `{"subjectCommonName": "<common name>"}`. Pass `description` or `collaborators` only
when the review shows one. The user confirmed these values, so each argument is a control's
type or text the user typed, character for character. Make this call alone, and read its
result before any other call: the new application's ID exists only in that result, so
`subscribe_to_virtual_topic` has nothing to pass until it comes back.

- **It returns the application:** go to step 4 with the application ID the result returns, and
  keep the link to the application's credentials, when the result carries one, for step 4's
  answer.
- **It returns an error:** no application exists, and this turn makes no other call: no second
  `create_application`, no lookup of other applications, no subscription and no access request. The user
  asked for a new application, so one they already have is no substitute. Relay the error's
  reason once, with the application named. When the reason rejects a value, as a name already
  in use does, show the review again with *to give* in that cell, and end on its question.

## 4. Subscribe

Call `subscribe_to_virtual_topic` with the virtual topic's `id` and the application's ID.

- **Success:** the answer holds these parts, in this order:
  1. For an application step 3 created: that it was created, by name. When the
     `create_application` result carried a link to its credentials, give the link exactly as it
     came back. For SASL credentials EEM generated, say that the EEM UI shows them there once.
  2. Which application is subscribed to which virtual topic, by name and alias.
  3. For a request that also asked for client code, or for connection configuration beyond
     the properties file, as *"Subscribe me to parcel-scans and generate a Java consumer."*,
     and for no other, two sentences, with what the request also asked for in the
     slot, as *the Java consumer*: *"I have not written `<what it also asked for>`: the `eem-signup` skill
     subscribes applications and writes no client code, and no configuration beyond the
     connection properties. The Event Endpoint Management UI's catalog has sample client code for
     each topic under **Code accelerator**."*
  4. When the result carries a `kafkaPropertiesFile`, the offer to save it, word for word, as
     the answer's last sentence: *"Shall I save the connection properties to
     `<application>-<alias>.properties` in your working folder?"* A character of the name or the alias that a file name cannot hold becomes `-`,
     here and in the file the save writes.

  A result with no `kafkaPropertiesFile` gets no offer, and the answer ends on its last
  statement. Keep the `kafkaPropertiesFile` text out of this answer and every later one: the
  saved file is where the user reads it, and *The save* names the one case with no file. The
  reminder about its placeholders goes with the saved file, in *The save* below, and not with
  the offer.
- **The save.** The user's reply to the offer decides:
  - **A yes**, or a later request in this conversation to save the file: check that the
    working folder holds no file of the name the offer gave, then write the
    `kafkaPropertiesFile` text to it, unchanged. Then give the file's full path, as plain text,
    and the reminder: before a client uses the file, the user replaces each placeholder in
    angle brackets, such as `<YOUR_USERNAME>`, with its real value, and the sample `group.id`,
    `my.consumer.group.id`, with the client's own consumer group. Leave the `group.id` out of
    the reminder when the file sets none. Those edits are the user's to make in the file: ask
    for none of the values. End on the reminder.
  - **A file of that name is already there:** say so, give its path, and write nothing. A
    name the user gives in reply is where the next save goes.
  - **This session has no tool that writes a file, or the write is refused:** say so, and give
    the `kafkaPropertiesFile` text in one code block, unchanged, with the reminder.
  - **A no:** say in one sentence that the connection properties are not saved, and end there.
  - **A later request to show the file:** give its path when it is saved, and the offer again
    when it is not.
- **Already subscribed:** the error says this application already subscribed to the virtual
  topic. Report the subscription as in place, not as a failure, and do not call again. The
  error carries no connection properties, so the answer makes no offer to save any.
- **The virtual topic requires approval**, says the error, naming
  `request_access_to_virtual_topic`: that is step 2's control, read late. Make no such
  call: go to step 3's lookup, then to step 5's review.
- **Any other error:** relay its reason, with the application and the virtual topic named in
  place of the IDs its text embeds.
  For an application step 3 created, say first that it was created, with its credentials link
  as *Success* gives it: the application exists though the subscription does not. The answer
  ends one of two ways:
  - **The reason is the application's credentials against the virtual topic's security
    controls:** end on this offer, word for word,
    as the answer's last sentence: *"Shall I show you the review of a new application that can
    subscribe to `<alias>`?"* It is an offer: this turn makes no further call and shows no
    review. A yes starts step 3's *A new application*; a no gets one sentence, that nothing
    was created.
  - **Any other reason:** the reason is the answer's last sentence. What to do about it is the
    user's next request.

## 5. Request access

This turn ends on a review of the request, for the application step 3 picked:
`request_access_to_virtual_topic` is the first call of a later turn. An application
created from step 3's review of both writes goes straight to *The call*.

The review opens on *"Nothing is sent until you confirm the complete review."*, word for
word, over a one-row table with these columns, in this order:

| Application | Contact | Justification | Requests access to |
|---|---|---|---|

*Application* is the `name` from step 3's result, and *Requests access to* the virtual
topic's alias. *Contact* is the contact the user typed for this request, as typed: no
result holds one. *Justification* is what the owner reads to decide: one or two sentences
you draft from the purpose the user stated, adding nothing they did not say. A value the
user has not given reads *to give*, and with no purpose stated you draft none.

The review ends on one of two questions, word for word:

- **A cell reads *to give*:** *"What `<values>` should the access request have?"*, with
  *contact*, *justification* or *contact and justification* as `<values>`.
- **Otherwise:** *"Shall I request access to `<alias>` for `<application>`?"*

A reply is handled as step 3's review handles one: a decline gets one sentence, that
nothing was sent.

**The call.** After the yes *Every answer* requires, call `request_access_to_virtual_topic`
once, alone: the virtual topic's `id` as `virtualTopicId`, the application's ID as
`applicationId`, and the reviewed contact and justification as `contact` and
`description`, character for character.

- **It returns an `id`:** for an application step 3 created, say first that it was created,
  with its credentials link, as step 4's *Success* does. Say that access to `<alias>` is
  requested for `<application>` and that the owner decides, give the owner contact step
  1's result carries, and end on *"You can ask about this request at any time to get its
  status."* Nothing is subscribed until the owner approves, so offer no connection
  properties.
- **A request for access already exists:** this application has a pending or approved
  request on the virtual topic. Say so, and end there.
- **Any other error:** nothing was sent, and the turn makes no other write, also when the
  error names `subscribe_to_virtual_topic`: the user confirmed a request, not a
  subscription. Answer as step 4's *Any other error* does, its offer reading *request
  access to* for *subscribe to*.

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

A concept question — what an application is, when an approval control applies, what a
subscription gives you — gets the part this skill's tools ground, then the **EEM product documentation**
for the concept:

- Answer the part this skill's tools ground: an instance fact the question names. A definition
  names none, so its answer starts at the next bullet.
- If a documentation tool in this session answers the concept, you may answer from that tool.
- Then say that the EEM product documentation covers the concept.

Instance facts — what exists, what state it is in, how many — come from a tool call in every
case, whatever a documentation tool says.
