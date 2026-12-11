# eem-document

The eem-document skill is for topic owners. It finds the topics on one of your Kafka clusters, drafts a description and tags for each, and adds the topics that you confirm as source topics in your Event Endpoint Management instance. It also reports which of your topics are published.

For example:

- "What clusters do I have?"
- "Document the topics on `prod-2`."
- "Which of my topics are published?"
- "Connect a new cluster called `orders-cluster`."

## Before you begin

To set up the Event Endpoint Management MCP server, see [Configuring clients for the MCP server](https://ibm.biz/eem-mcp-config).

To use this skill, you must have the `author` role in Event Endpoint Management. The MCP server only provides access to the tools that your role allows, so a user without the `author` role cannot access the cluster and source topic tools. If the MCP server registered successfully, but the skill reports that its tools are not in the session, then check your role before you check your MCP server configuration. Your Event Endpoint Management administrator can assign the role.

## What the skill does

The skill uses these tools of the Event Endpoint Management MCP server: `find_clusters`, `discover_cluster_topics`, `create_source_topics`, `find_source_topics`, `find_virtual_topics`, and `add_cluster`.

- **Documenting topics.** The skill reads the topic names on the Kafka cluster and shows you a table with all the topics that are not already added to Event Endpoint Management, with the description and tags for each topic. Review the topics and confirm that you want to add them. Provide a contact email address for the topics that you want to add.
- **Schemas and sample messages.** The skill adds a schema or a sample message when you provide one. If a sample message contains personal data (such as an email address), the skill removes this data and advises you what data was removed.
- **Topic names that are already in use.** If another user has previously defined a source topic with the same name, then the whole batch add of source topics fails. The skill then proposes an alternative unique name in a new source topic review.
- **Publication state.** When you ask which of your topics are published, the skill reports each topic as published, unpublished, archived, or with no virtual topic yet.
- **Connecting a cluster.** The skill gives you a link to the **Add cluster** wizard in the Event Endpoint Management UI, with the cluster name and servers fields completed. Enter the cluster credentials in the wizard, never in the agent conversation.

## What the skill does not do

The MCP server cannot edit or delete an existing asset, so for these tasks the skill tells you which Event Endpoint Management UI page to use:

- Editing a source topic's description. The skill drafts the text for you to paste.
- Editing or deleting a cluster, and deleting a source topic.
- Checking a cluster's connection status.

To publish a source topic as a virtual topic, the skill forwards your request to the eem-share skill (if eem-share is installed).
