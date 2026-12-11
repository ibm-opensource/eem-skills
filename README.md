# Event Endpoint Management skills

This repository provides agent skills for IBM Event Endpoint Management. With these skills, a coding agent such as Claude Code or IBM Bob works with your Event Endpoint Management instance through the Event Endpoint Management MCP server. The agent can add a Kafka cluster's topics to Event Endpoint Management, publish them as virtual topics, find published topics in the catalog, subscribe your applications to them or request access, and approve or reject the access requests made to your topics.

## The skills

[`eem-discover`](skills/eem-discover/README.md) finds topics in your instance's catalog and shows the details of a topic: its schema, sample events, controls and owner contact details. For example, you can ask which topics carry order events, or what `orders.web` contains and who owns it. eem-discover is a read-only skill.

[`eem-signup`](skills/eem-signup/README.md) subscribes one of your applications to a virtual topic, or creates a new application to subscribe with. For a topic that needs the owner's approval, it sends an access request. The skill shows you a review before it creates an application or sends a request. After a subscription, it offers to save the connection properties to a file.

[`eem-document`](skills/eem-document/README.md) is for topic owners. The skill finds the topics on one of your Kafka clusters, drafts a description and tags for each, and adds the topics that you confirm as source topics. It also reports which of your topics are published. To connect a new cluster, the skill links you to the **Add cluster** wizard in the Event Endpoint Management UI, with the cluster name and servers filled in.

[`eem-share`](skills/eem-share/README.md) is for topic owners. The skill publishes a virtual topic to one or more gateway groups. If no virtual topic exists yet, it creates one from a source topic that you own, after you confirm a review. It also unpublishes and archives virtual topics, and approves or rejects access requests. To delete a virtual topic, the skill tells you which Event Endpoint Management UI step to use.

Passwords and other credentials are never shown in the agent conversation. You can view credentials only in the Event Endpoint Management UI.

## Install

```sh
# All four skills
npx skills add https://github.com/ibm-opensource/eem-skills.git

# One skill
npx skills add https://github.com/ibm-opensource/eem-skills.git --skill eem-discover

# For a specific agent
npx skills add https://github.com/ibm-opensource/eem-skills.git -a claude-code
npx skills add https://github.com/ibm-opensource/eem-skills.git -a bob

# Update installed skills to the latest version
npx skills update
```

## Requirements

The skills use the Event Endpoint Management MCP server, which is available in Event Endpoint Management 11.10.0 and later. To register the server with your agent, see [Configuring clients for the MCP server](https://ibm.biz/eem-mcp-config).

The MCP server shows each user only the tools that their Event Endpoint Management role allows. Each skill checks that its tools are available before it answers. If a tool is missing, the skill stops and links to the setup page. If you see that message although the server is registered, check that you have the role that the skill needs. Your Event Endpoint Management administrator can assign it.

| Skill | Role needed | Event Endpoint Management MCP tools used by the skill |
|---|---|---|
| `eem-discover` | `viewer` or `author` | `find_event_endpoints` |
| `eem-signup` | `viewer` or `author` | `find_event_endpoints`, `find_applications`, `subscribe_to_virtual_topic`, `create_application`, `request_access_to_virtual_topic` |
| `eem-document` | `author` | `find_clusters`, `add_cluster`, `discover_cluster_topics`, `create_source_topics`, `find_source_topics`, `find_virtual_topics` |
| `eem-share` | `author` | `find_source_topics`, `find_virtual_topics`, `find_gateway_groups`, `publish_virtual_topic`, `find_event_endpoints`, `create_virtual_topic`, `unpublish_virtual_topic`, `archive_virtual_topic`, and optionally `find_access_requests` and `resolve_access_request` |

Without its two optional tools, eem-share still works, and you approve access requests in the Event Endpoint Management UI.

## Feedback

Report a problem or ask for a change by opening an issue. This repository does not accept pull requests.

## License

Apache-2.0. See [LICENSE](LICENSE).
