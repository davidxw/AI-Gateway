---
name: Semantic Caching
architectureDiagram: images/semantic-caching.gif
categories:
  - Platform Capabilities
  - Models Usage
services:
  - Azure Managed Redis
  - Azure OpenAI
shortDescription: Explore API Management semantic caching with Azure Managed Redis and Azure OpenAI.
detailedDescription: Configure API Management semantic caching with Azure Managed Redis and an embeddings backend. APIM compares Chat Completions prompts against cached prompts and can return a cached response when the similarity threshold is met.
tags: []
authors:
  - vieiraae
---

# APIM ❤️ AI Foundry

## [Semantic Caching lab](semantic-caching.ipynb)

[![flow](../../images/semantic-caching.gif)](semantic-caching.ipynb)

Playground to try the [APIM semantic caching policy](https://learn.microsoft.com/azure/api-management/azure-openai-semantic-cache-lookup-policy) with Azure Managed Redis and an Azure AI Foundry endpoint.

APIM uses an embeddings backend to compare each Chat Completions prompt with cached prompts in Redis. A sufficiently similar match (threshold `0.8`) can return the cached response without calling the chat model. On a miss, APIM forwards the request to the model and caches the response for 120 seconds. The notebook repeats an identical prompt and displays Redis hit/miss counters; response time alone does not prove a cache hit.

### Example result

Illustrative response times from a previous run; timings vary and do not independently confirm cache hits.
![result](result.png)

### Prerequisites

- [Python 3.12 or later version](https://www.python.org/) installed; select a Python 3.12+ notebook kernel
- [VS Code](https://code.visualstudio.com/) installed with the [Jupyter notebook extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) enabled
- [uv](https://docs.astral.sh/uv/) — run `uv sync` from the repo root using your approved package feed; Windows ARM64 setup notes are in the [lab fixes checklist](../lab_fixes.md)
- [An Azure Subscription](https://azure.microsoft.com/free/) with [Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#contributor) + [RBAC Administrator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#role-based-access-control-administrator) or [Owner](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#owner) roles
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) installed and [Signed into your Azure subscription](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively)

### 🚀 Get started

Open the [Jupyter notebook](semantic-caching.ipynb) and follow its steps. The lab targets Australia East using the `lab-semantic-caching` resource group. If that group still exists in UK South, do not reuse it: APIM and Redis inherit the group's location. Before deploying, confirm the Azure CLI target subscription and required roles; check availability, lifecycle, SKU, API support, and quota for both the chat and embedding models, plus the APIM and Azure Managed Redis SKUs in the selected region. From the lab folder, run `az bicep build --file main.bicep` and `python -c "import xml.etree.ElementTree as ET; ET.parse('policy.xml')"` to validate Bicep and policy XML separately. After changing configuration, rerun notebook initialization and deployment. If deployment fails, inspect nested deployment operations for the underlying error. After deployment, run the repeated-prompt test and check Redis hit/miss counters; use APIM tracing if needed.

### Redis capacity during deployment

If Azure returns `CacheCapacityUnavailable` for `Balanced_B0`, check the [Azure Managed Redis pricing](https://azure.microsoft.com/pricing/details/managed-redis/) for `Balanced_B1`. To try B1, change `rediscache_sku` in notebook step 0, rerun that cell, and rerun step 2 in the same resource group. B1 capacity is not guaranteed. If you choose a different region instead, use a new resource group name and recheck regional prerequisites. A failed deployment can leave resources in the original group.

### 🗑️ Clean up resources

When you're finished with the lab, you should remove all your deployed resources from Azure to avoid extra charges and keep your Azure subscription uncluttered.
Use the [clean-up-resources notebook](clean-up-resources.ipynb) for `lab-semantic-caching`. If you deployed to `lab-semantic-caching-australiaeast`, clean up that group separately.
