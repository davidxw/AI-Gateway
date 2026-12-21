---
name: Token Rate Limiting
architectureDiagram: images/token-rate-limiting.gif
categories:
  - Governance & Responsible AI
  - Platform Capabilities
services:
  - Azure OpenAI
shortDescription: Control costs and prevent abuse with token-based rate limiting policies.
detailedDescription: Configure an APIM token-per-minute limit keyed by subscription ID, then compare how direct HTTP and the Azure OpenAI Python SDK calls experience the limit.
tags: []
authors:
  - vieiraae
---

# APIM ❤️ AI Foundry

## [Token Rate Limiting lab](token-rate-limiting.ipynb)

[![flow](../../images/token-rate-limiting.gif)](token-rate-limiting.ipynb)

Playground to try the APIM [`llm-token-limit` policy](https://learn.microsoft.com/azure/api-management/llm-token-limit-policy) with an Azure AI Foundry endpoint.

The policy limits this APIM subscription to 100 prompt and completion tokens per minute. The HTTP and SDK tests share the same counter because it is keyed by subscription ID. Prompt estimation is disabled, so APIM uses actual usage returned from each model response; calls already in flight can exceed the limit before later calls receive `429`. Use APIM tracing to distinguish a policy rejection from a `429` returned by the model backend.

### Prerequisites

- [Python 3.12 or later version](https://www.python.org/) installed; select a Python 3.12+ kernel for the notebook
- [VS Code](https://code.visualstudio.com/) installed with the [Jupyter notebook extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) enabled
- [uv](https://docs.astral.sh/uv/) — run `uv sync` from the repo root using your approved package feed; Windows ARM64 setup notes are in the [lab fixes checklist](../lab_fixes.md)
- [An Azure Subscription](https://azure.microsoft.com/free/) with [Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#contributor) + [RBAC Administrator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#role-based-access-control-administrator) or [Owner](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#owner) roles
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) installed and [Signed into your Azure subscription](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively)

### 🚀 Get started

Open the [Jupyter notebook](token-rate-limiting.ipynb). Before deploying, verify that the configured model version supports new deployments, the Chat Completions API, SKU, and capacity in the selected region. Compile `main.bicep` and parse `policy.xml` separately, then confirm the Azure CLI is using the intended subscription. Run the HTTP and SDK test cells separately; they share a token bucket. Both tests retry `429` responses using the server's retry header, or wait 60 seconds if it is missing or invalid. SDK automatic retries are disabled so each attempt is visible. Interrupt the cell if throttling persists, and use an APIM trace to verify which component returned a `429`.

### 🗑️ Clean up resources

When you're finished with the lab, you should remove all your deployed resources from Azure to avoid extra charges and keep your Azure subscription uncluttered.
Use the [clean-up-resources notebook](clean-up-resources.ipynb) for that.
