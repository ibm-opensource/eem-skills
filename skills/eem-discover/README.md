# eem-discover

The eem-discover skill helps an application developer find virtual topics in the catalog of their Event Endpoint Management instance, and learn enough about a topic to decide whether to use it.

For example:

- "What topics are available?"
- "Is there a topic with order events?"
- "What does `orders.web` contain, and who owns it?"

## Before you begin

To set up the Event Endpoint Management MCP server, see [Configuring clients for the MCP server](https://ibm.biz/eem-mcp-config).

To use this skill, you must have the `viewer` or `author` role in Event Endpoint Management. The MCP server only provides access to the tools that your role allows, so a user who has only the `admin` role cannot access the catalog tool. If the MCP server registered successfully, but the skill reports that its tools are not in the session, then check your role before you check your MCP server configuration. Your Event Endpoint Management administrator can assign the role.

## What the skill returns

The skill uses the `find_event_endpoints` tool of the Event Endpoint Management MCP server. It lists published and archived virtual topics that are public or published to a group that you belong to.

A search returns a table of matching topics with the following information:

- Name.
- Capability: consume or produce.
- Tags.
- Description.

When you ask about one topic by name, the skill returns the following information:

- Description, tags and encoding.
- Schema. If the topic owner did not publish a schema, then the skill reports that the topic has no schema and shows the sample events instead.
- Sample events.
- Owner contact details.
- Each virtual topic that you can see, with its alias (which is the name that your application uses to connect).
- The security controls of each virtual topic, such as Approval, Mutual TLS, OAuth2, or SASL credentials, and what each one asks of your application.
- The event data controls of each virtual topic: Quota enforcement, Redaction, Schema filtering, Schema enforcement, or Content filtering.
- The status of your own access request, if the virtual topic needs approval: none yet, pending, approved, or rejected. Other users' requests are not shown.

## When a topic is not found

If no topic matches your request, it might still exist but not be visible to you. The topic owner or your Event Endpoint Management administrator can advise you.

## What the skill does not do

The eem-discover skill does not subscribe, connect, or change anything. If the eem-signup skill is installed, eem-discover forwards a subscription request to that skill. For questions about Event Endpoint Management concepts, such as installing a gateway, the skill points you to the Event Endpoint Management documentation.
