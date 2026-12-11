# Approving or rejecting an access request

*Deny* and *reject* are one decision: `resolve_access_request` takes `approve` or `deny`,
and a denied request's `status` is `rejected`. No reason is stored: when the user gives
one, say that Event Endpoint Management keeps none.

**No resolve before a yes.** The user named a virtual topic, not a request, so the turn
that finds the request ends on its *Confirm to* sentence, and `resolve_access_request` is
the first call of the turn that confirms.

**A virtual topic that is not published**, an archived one included, resolves no request:
make no call, *Find* included, and say that its requests wait until it is published again.

1. **Find.** Call `find_access_requests` with the virtual topic's `id` as `virtualTopicId`,
   or with no filter when the user named no virtual topic.
2. **Review.** Write one sentence for each request: *"`<virtual topic>` has a pending access
   request from the application with the ID `<applicationId>`."* The record holds no name
   for the application, and the review shows nothing else of the request: who asked and why
   are under **Access requests** in the Event Endpoint Management UI.
   - **One request.** Last sentence: *"Confirm to approve it: the application is then
     subscribed to `<virtual topic>`, and the approval is final."*, or *"Confirm to reject
     it: you can still approve it later."*
   - **Several, and the user asked for all of them.** Last sentence: *"Confirm to approve
     these `<count>` requests."*, or *reject*. Otherwise end on the choice of which one, as
     *Every answer* says.
3. **Resolve**, in the turn that confirms: call `resolve_access_request` with the request's
   `id` as `requestId` and its `virtualTopic.id` as `virtualTopicId`, both as *Find*'s
   result gave them, and the `decision`. Report what the result's `status` says:
   - `approved`: *"The request is approved, and the application `<applicationId>` is now
     subscribed to `<virtual topic>`."*
   - `rejected`: *"The request is rejected. You can still approve it later."*
   - An error: relay it once, and make no second call. *Not found* means no such request
     among those this user can resolve, not that none exists.

**No pending request** in *Find*'s result: answer from the `requests` of the `approval`
control in the virtual topic's record.

- **A `rejected` request, asked to approve:** review it as *Review* does, as *a request you
  rejected*, and on the yes resolve it with its `id` there and the record's `id`. Asked to
  reject it, say that it is rejected already.
- **An `approved` request:** say that it is approved already and its application
  subscribed. Asked to reject it, the last sentence is *"The source topic's **Manage** tab
  in the Event Endpoint Management UI is where you remove that subscription."*
- **Neither:** *"`<virtual topic>` has no pending access requests."*
- **No `approval` control:** say that `<virtual topic>` takes no access request.
