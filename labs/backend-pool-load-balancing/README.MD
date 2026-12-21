---
name: Backend Pool Load Balancing
architectureDiagram: images/backend-pool-load-balancing.gif
categories:
  - Platform Capabilities
services:
  - Azure AI Foundry
  - Azure OpenAI
shortDescription: Built-in load balancing using APIM backend pool functionality across multiple Azure AI Foundry endpoints.
detailedDescription: This lab demonstrates priority-based failover across Azure AI Foundry endpoints using an Azure API Management backend pool. The four GlobalStandard deployments model a primary with two equally weighted fallbacks and a last-resort backend.
tags: []
authors:
  - vieiraae
---

# APIM ❤️ AI Foundry

## [Backend pool Load Balancing lab](backend-pool-load-balancing.ipynb)

[![flow](../../images/backend-pool-load-balancing.gif)](backend-pool-load-balancing.ipynb)

Playground to try the built-in load balancing [backend pool functionality of APIM](https://learn.microsoft.com/azure/api-management/backends?tabs=bicep) to a list of Azure AI Foundry endpoints.
The lab demonstrates the priority pattern used for provisioned throughput (PTU) with consumption fallback. All four deployments in this lab use `GlobalStandard`: one primary, two equally weighted fallbacks, and one last-resort backend.

### Example result from an earlier run

![result](result.png)

### Prerequisites

- [Python 3.12 or later version](https://www.python.org/) installed
- [VS Code](https://code.visualstudio.com/) installed with the [Jupyter notebook extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) enabled
- [uv](https://docs.astral.sh/uv/) — run `uv sync` from the repo root to install dependencies
- [An Azure Subscription](https://azure.microsoft.com/free/) with [Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#contributor) + [RBAC Administrator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#role-based-access-control-administrator) or [Owner](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#owner) roles
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) installed and [Signed into your Azure subscription](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively)

### 🚀 Get started

Open the [Jupyter notebook](backend-pool-load-balancing.ipynb) and run the paced direct HTTP test after deployment. The test stops at the first client-facing `429` or `503` and plots that response alongside successes. To verify failover, look for a backend `429` and a successful retry on a fallback in an [APIM trace](../../tools/tracing.ipynb). Run the optional SDK check separately so it doesn't compete with the HTTP test for capacity.

### 🗑️ Clean up resources

When you're finished with the lab, you should remove all your deployed resources from Azure to avoid extra charges and keep your Azure subscription uncluttered.
Use the [clean-up-resources notebook](clean-up-resources.ipynb) for that.
