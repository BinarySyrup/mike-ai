# MikeAI: Azure AI Foundry Agent Setup

## Purpose

This guide describes the Microsoft Foundry configuration required by the existing MikeAI API. The API connects to an already-created, versioned agent; it does not create or publish the agent during application startup.

## 1. Create or select the Foundry project

In the Microsoft Foundry portal, open the project that will host the MikeAI agent. Record the project endpoint shown in the project details. The endpoint must use HTTPS.

## 2. Deploy a model and configure the agent

Make sure the project has an available model deployment. Create or select the agent intended for MikeAI, select its model deployment, and enter the agent instructions in the Foundry agent configuration. Configure any tools the agent needs, then save and publish a version.

Record the exact agent name and published version. MikeAI references the agent by name and version, so changing either value requires updating the API configuration as well.

Keep a version-controlled copy of the exact agent Instructions text in [agent-instructions.txt](azure-ai-foundry/agent-instructions.txt). Replace its stub before treating it as the agent prompt, and keep it synchronized with Foundry.

## 3. Grant the API identity access

Authentication to Foundry is supported through a Microsoft Entra service principal account using client credentials. Create or select the service principal used by the API and grant it the least-privileged Foundry role that permits it to use the project and invoke the agent. Scope the assignment to the project where supported by your organization. Confirm access using your organization's Azure role and approval process.

For portal instructions, see [Create a Microsoft Entra service principal](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal).

Keep the client secret out of source control, screenshots, browser settings, and all `VITE_*` variables. Store it only in a protected server-side setting.

## 4. Configure the API

For local development, set these values in the repository-root `.env` file:

```text
AZURE_AI_PROJECT_ENDPOINT=<Foundry project endpoint>
AZURE_AI_AGENT_NAME=<exact agent name>
AZURE_AI_AGENT_VERSION=<published agent version>
AZURE_TENANT_ID=<Microsoft Entra tenant ID>
AZURE_CLIENT_ID=<service principal application ID>
AZURE_CLIENT_SECRET=<service principal client secret>
```

For production, add the same settings to the Azure Static Web Apps API application settings. These are server-side API settings; do not add them to the frontend build environment. Keep `ACCESS_CODES` and `SESSION_SECRET` configured as server-side settings as well.

## 5. Check the connection

After the settings are saved and the API is deployed, sign in to MikeAI and send a simple question. If the API cannot reach the agent, check the project endpoint, agent name and version, service principal credentials, role assignment, and any Foundry network restrictions. Do not include secrets or private user data in diagnostic screenshots or support material.

Screenshot files in `docs/azure-ai-foundry/screenshots/` use descriptive, lowercase kebab-case names without sequence numbers.

## Foundry project overview

![Microsoft Foundry project overview showing the project endpoint and masked API key](azure-ai-foundry/screenshots/project-overview.png)

## Agent details

![Microsoft Foundry agent details showing the agent name, model, instructions, and configured tools](azure-ai-foundry/screenshots/agent-details.png)

## File Search files

![Microsoft Foundry Attach files dialog showing the agent's File Search index and attached profile document](azure-ai-foundry/screenshots/agent-file-search.png)

## Further learning

[Microsoft Learn: AI agent fundamentals](https://learn.microsoft.com/en-us/training/modules/ai-agent-fundamentals/)
