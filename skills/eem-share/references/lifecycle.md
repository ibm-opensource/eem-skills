# Changing, unpublishing, archiving and deleting a virtual topic

Answer the request's case below from the record step 2 read: the state, the gateway
groups and `hasSubscriptions`. `<vt>` is the virtual topic's name. *The **Manage**
sentence* is *"The source topic's **Manage** tab in the Event Endpoint Management UI is
where you remove `<vt>`'s subscriptions first."*

A reply that confirms a *Confirm to* sentence makes the calls it names, and reports each as
its case does. An error no case predicts is relayed once, with no second call and no other
write in its place.

## Archive

- **Published:** call `archive_virtual_topic` with the `id`. Report that `<vt>` is archived
  on its gateway groups, naming them, that existing subscribers keep access, that new
  subscriptions stop, and that it re-publishes on those groups only. With `hasSubscriptions`
  false, add *"With no subscribers, unpublishing `<vt>` would also clear its gateway groups, so it
  could then be published on any group."*
- **Unpublished or archived:** no call. Say which: an unpublished virtual topic has nothing
  to archive.

## Unpublish

- **Published or archived, no subscribers:** call `unpublish_virtual_topic` with the `id`.
  Report that `<vt>` is unpublished, out of the catalog and off its gateway groups, and can
  be published on any available group. If the call answers `invalid: 409`, say that Event
  Endpoint Management refused the unpublish with no reason, and that an API Connect
  subscription, which the record does not list, also blocks one.
- **Published, has subscribers:** no call. Say that unpublishing needs no subscribers, and
  that archiving stops new subscriptions while existing subscribers keep access. Last
  sentence: *"Confirm to archive `<vt>` instead, or remove its subscriptions on the source
  topic's **Manage** tab in the Event Endpoint Management UI and ask again."*
- **Archived, has subscribers:** no call. End on the **Manage** sentence.
- **Unpublished:** no call. Say that `<vt>` is unpublished already.

## Several virtual topics

A request that names no virtual topic, as *"Archive it."*, with several in this
conversation, makes no write. List them in a table, one row each, with what the action does
to it, or why it does not apply: its state, or its subscribers, where an unpublish row
offers the archive. Last sentence: *"Confirm to archive `<vt>` and `<vt>`."*, with the
action asked for and only the topics it applies to. A reply that confirms makes one call for
each. When it applies to none, end on the table.

## Delete

No tool deletes, and only an unpublished virtual topic can be deleted.

- **Unpublished:** last sentence: *"**Delete** in the **Actions** menu on `<vt>`'s card
  removes it once you type its name to confirm."*
- **Published or archived, no subscribers:** last sentence: *"Confirm to unpublish `<vt>`;
  **Delete** in the **Actions** menu on its card then removes it."*
- **Has subscribers:** say that a delete needs `<vt>` unpublished, which needs no
  subscribers. Offer no archive: it leads to no delete. End on the **Manage** sentence.

## Change

- **A draft's alias, controls or visibility**, or a name or description in any state. Last
  sentence: *"**Edit** on `<vt>`'s card in the Event Endpoint Management UI is where you
  change it."*
- **A published virtual topic's alias or controls** are locked while it is published, and
  **its source topic's schema and message format** while any virtual topic on that source
  topic is published. The topics to unpublish first are that one, or for the schema every
  published virtual topic on the source topic, read as step 1's *A source topic named* does.
  For each that has subscribers, write the **Manage** sentence. Last sentence, when any has
  none: *"Confirm to unpublish `<vt>`."*, naming each such one. After the unpublish, say
  which are still published.
- **Adding a gateway group to a published virtual topic:** no tool here and no Event
  Endpoint Management UI step adds one. The Admin API accepts an update of the whole record
  with the group added.

## Publish an archived virtual topic on another group

- **Asked which groups it can be published to:** no call. Say that `<vt>` is archived and
  re-publishes on its original groups only, naming them. When it has no subscribers, add
  that unpublishing it clears them, so it can then be published on any available group.
- **Asked to publish it on another group, no subscribers:** say the same, then make step
  3's read. With the group available, the last sentence is *"Confirm to unpublish `<vt>`
  and publish it on `<gateway group>`."*: a reply that confirms calls
  `unpublish_virtual_topic`, then `publish_virtual_topic` with that group, and reports as
  step 4 does. Otherwise answer as step 3 does for that group, with *stays archived* for
  *stays a draft*.
- **Has subscribers:** no call. Say that `<vt>` re-publishes on its original groups only,
  naming them, and end on the **Manage** sentence.
