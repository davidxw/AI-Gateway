# Model Routing lab fixes

Date: 21 December 2026

## Deployment fixes

| Symptom | Fix | What to check in other labs |
| --- | --- | --- |
| Foundry model deployments returned `NotFound` even though the models assigned to each account were created. | In [deployments.bicep](../../modules/cognitive-services/v3/deployments.bicep), filter the model list by account once and use that list for both resource creation and outputs. Models without an account selector still target every account. | If a Bicep resource loop skips entries but an output loop reads every entry, make both loops use the same filtered list. Labs that share this module inherit the fix. |
| Azure rejected `DeepSeek-R1` version `1` with `ServiceModelDeprecated`. | Replaced it with `DeepSeek-V3.2` version `1` (`GlobalStandard`) in the [notebook](model-routing.ipynb) and [routing policy](policy.xml). The replacement was listed for the lab's Foundry account in East US 2. | Check the target account's model catalog for the model, version, SKU, and API capabilities. Update deployment settings, policy routes, and example requests together. |
| The APIM routing policy did not parse as XML. | Fixed expression attribute quoting and escaped the generic type brackets in [policy.xml](policy.xml), preserving the routing logic. | Parse policy XML before deploying; a Bicep build can succeed even when a policy loaded as text is malformed. |
| The nested APIM deployment rejected `inferenceAPIType=PassThrough` with `InvalidTemplate`. | Added `PassThrough` to the allowed values in [inference-api.bicep](../../modules/apim/v2/inference-api.bicep). The module already had a pass-through API definition, so no change to the notebook's API type or URL was needed. | Compare notebook parameters against the exact module version the lab references. Validate that module directly with the rejected value; top-level validation missed this mismatch. |

## Windows ARM64 setup workaround

This was a local install workaround, not a change to the repository's dependency declarations:

- Use the standalone `az` already on `PATH` and exclude the Python `azure-cli` package from the lab environment. This avoids its Windows `pymsalruntime` dependency.
- If `azure-storage-blob` selects a prerelease that pulls in `nanoarrow`, use the temporary constraint `azure-storage-blob<12.32.0`. The approved feed listed no Windows ARM64 `nanoarrow` wheels, and the source build failed. The dry run selected `azure-storage-blob==12.31.1` and resolved without `nanoarrow`.
- Keep using the approved package feed. Its metadata `404` errors were a separate issue; retry the dry run before changing more constraints.

## Verification

The lab's Bicep template compiled, the notebook and policy model references matched, and direct Azure validation of the v2 APIM module with `PassThrough` returned `Succeeded`. That is not an end-to-end deployment check. After a notebook configuration change, rerun initialization before step 2 so the notebook regenerates its deployment parameters, then test both Chat Completions and Responses through the gateway.
