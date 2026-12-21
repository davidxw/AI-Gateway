# AI Gateway lab preflight checklist

Review these checks before running a lab. Skip items for services or features the lab does not use.

## Before deploying

- [ ] Check the local setup. Select the lab's Python 3.12+ kernel, install dependencies from your approved feed, and confirm the standalone `az` is on `PATH` if you are using it. On Windows ARM64, see the setup notes below if installation fails.
- [ ] Confirm the Azure target. Check that the CLI is signed in to the intended subscription, you have the roles listed in the lab prerequisites, and the configured services and SKUs are available in the chosen regions.
- [ ] Check model lifecycle, deployment SKU, quota, and API support for the exact version in every target account and region. Look for restrictions on **new deployments**, not just whether a model appears in the catalog or still serves existing deployments. If you replace a model, update the deployment config, policy routes, and request examples together.
- [ ] Check model placement. In a backend pool, use the same model deployment name and version on every backend so a retried request can reach the same deployment on another backend. For account-specific placement, use the same filtered model list for resource creation and outputs, as in [deployments.bicep](../modules/cognitive-services/v3/deployments.bicep).
- [ ] Check the APIM API type and path. Match the notebook's `inferenceAPIType` and client URL to the module version the lab actually imports. If ARM rejects a parameter in a nested deployment, validate that module directly with the same value.
- [ ] Compile Bicep and parse APIM policy XML separately. Fix quoting and escape XML characters in policy expressions, such as `As&lt;JObject&gt;` inside an attribute. Bicep can compile successfully while loading malformed policy XML as text.
- [ ] Rerun notebook initialization after changing configuration, then rerun the deployment cell so it regenerates `params.json`. A successful build or validation does not prove that Azure can provision the resources.

## After deploying

- [ ] If deployment fails, inspect the failed nested deployment operations for the underlying error. A model `Create` rejected as `ServiceModelDeprecating` needs a model change; a `Read` that returns `NotFound` after successful creates warrants checking which resources the template outputs reference.
- [ ] Verify the lab through APIM using the APIs it demonstrates. In a backend-pool lab, check the failover behavior as well as a successful Chat Completions response. Only test Responses where the lab and model support it.

## Examples from previous fixes

### Model Routing (21 December 2026)

- The shared Foundry module now filters by account once and uses that list for both deployment creation and output reads. Models with no account selector still deploy to every account.
- Azure rejected `DeepSeek-R1` version `1` as deprecated. The [notebook](model-routing/model-routing.ipynb) and [routing policy](model-routing/policy.xml) now use `DeepSeek-V3.2` version `1` (`GlobalStandard`), which was listed in the target East US 2 account. The policy's XML expression quoting and escaping were also fixed.
- The [v2 inference API module](../modules/apim/v2/inference-api.bicep) already implemented `PassThrough`, but its parameter allowlist omitted it. Adding it preserved the notebook's API type and URL. The lab compiled and direct Azure validation of the nested module passed.

### Backend Pool Load Balancing (21 December 2026)

Azure rejected new deployments of `gpt-4o-mini` version `2024-07-18` on all four accounts. The [backend-pool notebook](backend-pool-load-balancing/backend-pool-load-balancing.ipynb) now uses `gpt-4.1-mini` version `2025-04-14` with `GlobalStandard` and capacity `1` for the failover exercise. Both request examples read the model name from `models_config`.

The replacement was listed with Chat Completions and `GlobalStandard` support in East US, Sweden Central, West US, and UK South. The catalog marked it `Legacy`, with an inference retirement date of 14 April 2027. That was a catalog check, not a deployment or inference test; recheck the version before running the lab.

## Windows ARM64 setup notes

This was a local install workaround, not a change to the repository's dependency declarations:

- Use the standalone `az` already on `PATH` and exclude the Python `azure-cli` package from the lab environment. This avoids its Windows `pymsalruntime` dependency.
- If `azure-storage-blob` selects a prerelease that pulls in `nanoarrow`, use the temporary constraint `azure-storage-blob<12.32.0`. The approved feed listed no Windows ARM64 `nanoarrow` wheels, and the source build failed. The dry run selected `azure-storage-blob==12.31.1` and resolved without `nanoarrow`.
- Keep using the approved package feed. Its metadata `404` errors were a separate issue; retry the dry run before changing more constraints.
