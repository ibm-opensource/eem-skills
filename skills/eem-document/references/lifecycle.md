# Changing a schema, deleting a source topic and deleting a cluster

Each answer says where in the EEM UI the request is done, and which virtual topics it
waits for. *The join* is step 5's.

**Unpublishing a virtual topic is `eem-share`'s write.** Two sentences below have a form
for a session with `eem-share` installed and one for a session without it. `eem-share` is
installed when the skills this session lists hold its name, as *Hand off to an installed
skill* reads them.

## Changing a registered topic's schema or encoding

The answer's first sentence is *"No tool here changes a source topic's schema or
encoding."* Then the path: **Manage > Topics**, the topic, the **Information** tab, **Edit
information**. The UI locks that form while any virtual topic of the topic is published.
Before writing the answer, read the join, and name each published one, or say that none is
published. Each published one is unpublished first, which EEM allows once it has no
subscribers, so give each one sentence, chosen from its `hasSubscriptions`:

- False, `eem-share` installed: *"`<virtual topic>` has no subscribers: ask to unpublish
  it, and the `eem-share` skill does it."*
- False, `eem-share` not installed: *"`<virtual topic>` has no subscribers: unpublish it
  with **Unpublish** on its tile, on the source topic's **Virtual topics** tab in **Manage >
  Topics**."*
- True: *"`<virtual topic>` has subscribers, so its tile offers **Archive** in place of
  **Unpublish**: it can be unpublished only once its subscriptions are removed, on the
  topic's **Manage** tab."*

These sentences are all the answer says about unpublishing or **Archive**.

## Deleting a source topic

**Manage > Topics**, the trash icon, with the topic's name typed in. The icon shows only to
the owner, and only when no virtual topic of the topic is published or archived; a delete
also removes the topic's unpublished virtual topics. Read the join, then give each
published or archived virtual topic of the topic one sentence, chosen by its state and its
own `hasSubscriptions`:

- Published, `hasSubscriptions` false: the schema change's *False* sentence above, in the
  form this session takes.
- Published, `hasSubscriptions` true: *"`<virtual topic>` has subscribers, so its tile
  offers **Archive** instead of **Unpublish**, and archiving it still blocks the delete
  until its subscriptions are removed, on the topic's **Manage** tab."*
- Archived, `hasSubscriptions` true: *"`<virtual topic>` is archived and blocks the
  delete until its subscriptions are removed, on the topic's **Manage** tab, with
  **Remove** beside each application; it then returns to unpublished by itself."*
- Archived, `hasSubscriptions` false, `eem-share` installed: *"`<virtual topic>` is
  archived with no subscribers and blocks the delete: ask to unpublish it, and the
  `eem-share` skill does it."*
- Archived, `hasSubscriptions` false, `eem-share` not installed: *"`<virtual topic>` is
  archived with no subscribers, so the record shows no subscription to remove: it blocks
  the delete, and its tile offers only **Publish**."*

Two virtual topics of one source topic can need different sentences, so read
`hasSubscriptions` on each, and its state as step 5 reads it. These sentences are
everything the answer says about subscribers.

## Deleting a cluster

**Manage > Clusters**, the trash icon, with the cluster's name typed in, shown only to the
owner of a cluster with no source topics. Read `find_source_topics`, keep the topics whose
`clusterId` is the cluster's, and read the join for them. Name each topic and each of its
published or archived virtual topics, then give the order, each step with its place: each
of those virtual topics first, with the sentence the source topic's delete gives it; then
each topic's delete; then the cluster's.
