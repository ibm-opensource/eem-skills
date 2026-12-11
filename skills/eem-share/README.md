# eem-share

The eem-share skill is for topic owners. It creates a virtual topic from a source topic that you own and publishes it to the catalog of your Event Endpoint Management instance, on one or more gateway groups. It also unpublishes and archives virtual topics, and approves or rejects access requests.

For example:

- "Publish `orders-draft` to `gwgroup1`."
- "Create a virtual topic on `orders-v1` with Mutual TLS."
- "Which gateway groups can I publish `orders-draft` to?"
- "Archive `orders-v1`."
- "Who has requested access to my topics?"

## Before you begin

To set up the Event Endpoint Management MCP server, see [Configuring clients for the MCP server](https://ibm.biz/eem-mcp-config).

To use this skill, you must have the `author` role in Event Endpoint Management. The MCP server only provides access to the tools that your role allows, so a user without the `author` role cannot access the tools to create and publish virtual topics. If the MCP server registered successfully, but the skill reports that its tools are not in the session, then check your role before you check your MCP server configuration. Your Event Endpoint Management administrator can assign the role.

## What the skill does

The skill uses these tools of the Event Endpoint Management MCP server: `find_virtual_topics`, `find_source_topics`, `find_gateway_groups`, `create_virtual_topic`, `publish_virtual_topic`, `unpublish_virtual_topic`, `archive_virtual_topic`, and `find_event_endpoints`. To manage access requests, it also uses `find_access_requests` and `resolve_access_request`.

- **Creating a virtual topic.** The skill shows you a review of the proposed virtual topic first: the name and alias, the security controls, who can see the topic, the event data controls, and the gateway group to publish to (if you requested to publish it). The skill suggests a value for each property that you did not supply, and asks you for any property that it cannot suggest. No virtual topic is created until you confirm the review. **Note:** None of a virtual topic's properties can be edited with the MCP server after it is created.
- **Publishing.** If you name the virtual topic and the gateway group, the skill publishes the virtual topic in one step. The skill then advises you what properties of the virtual topic cannot be edited after it is published: the alias, the security controls, and the source topic's schema. Gateway groups can be added to a published topic, but not removed.
- **Security controls.** Event Endpoint Management accepts only the combinations of security controls that your organization defines as client authentication sets. If the skill reports that the authentication set you want is not available, then ask your Event Endpoint Management administrator to add the authentication set in the Event Endpoint Management UI.
- **Unpublishing and archiving.** Archiving stops new subscriptions to a virtual topic, but allows existing subscriptions to continue. Unpublishing removes the topic from the catalog, and is possible only when the topic has no subscribers. If you ask to unpublish a topic that has subscribers, the skill offers to archive it instead.
- **Access requests.** The skill shows the pending requests on your virtual topics. The skill asks you to confirm before it approves or rejects a request. An approval subscribes the application to the virtual topic and cannot be undone. The requester's name, contact details and reason are shown in the Event Endpoint Management UI only, you cannot view personal information in the agent conversation.

## What the skill does not do

The MCP server cannot edit or delete an existing asset, so for these tasks the skill tells you which Event Endpoint Management UI step to use:

- Editing an unpublished virtual topic's alias, controls or visibility.
- Deleting a virtual topic.
- Removing subscribers.

If the source topic is not added yet, the skill forwards your request to the eem-document skill (if it is installed).
