# eem-signup

The eem-signup skill subscribes one of your applications to a virtual topic in your Event Endpoint Management instance, and requests access when the topic owner must approve each subscription. It can also create a new application to subscribe with.

For example:

- "Subscribe me to `orders-v1`."
- "Subscribe a new application to the payments topic."
- "Request access to `customer-updates`."
- "Which of my applications can subscribe to `orders-v1`?"

## Before you begin

To set up the Event Endpoint Management MCP server, see [Configuring clients for the MCP server](https://ibm.biz/eem-mcp-config).

To use this skill, you must have the `viewer` or `author` role in Event Endpoint Management. The MCP server only provides access to the tools that your role allows. If the MCP server registered successfully, but the skill reports that its tools are not in the session, then check your role before you check your MCP server configuration. Your Event Endpoint Management administrator can assign the role.

## What the skill does

The skill uses these tools of the Event Endpoint Management MCP server: `find_event_endpoints`, `find_applications`, `subscribe_to_virtual_topic`, `create_application` and `request_access_to_virtual_topic`.

- **Subscribing an existing application.** If exactly one of your applications can subscribe to the virtual topic, the skill subscribes it. If several can, or the topic has several virtual topics, the skill lists them and asks you to choose.
- **Creating an application.** The skill shows you a draft of the new application first. You supply the name and the contact details. The required credentials are defined in the virtual topic's security controls. Nothing is created until you supply name and contact details and confirm.
- **Requesting access.** If the topic owner must approve each subscription, the skill shows you a draft of the access request first: the application, your contact details and the justification. The skill drafts the justification from the purpose that you provide. Nothing is sent until you confirm the draft. After you confirm the draft, you can ask for the status of your request: pending, approved or rejected.
- **Saving the connection properties.** After a subscription, the skill offers to save the connection properties to a file in your working folder. Before you use the file, replace each placeholder in angle brackets, such as `<YOUR_USERNAME>`, with its real value. The skill does not overwrite an existing file.

Passwords and other credentials are never shown in the agent conversation. You can view your application's credentials in the Event Endpoint Management UI. Generated credentials are shown only once.

## What the skill does not do

The eem-signup skill does not write client code. The **Code accelerator** section of the virtual topic in the Event Endpoint Management UI catalog page provides sample client code. An archived virtual topic does not accept new subscriptions, so the skill names the topic owner instead.
