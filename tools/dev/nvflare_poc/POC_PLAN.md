# Healthcare/research platform integration: PoC plan

Updated **2026-12-03**. This plan describes a general-purpose integration of a
healthcare/research platform with NVFlare and MLCommons Policy Fabric. Roles
below describe component responsibilities, not commitments by any organization
to operate services or perform validation.

## Objective and scope

Demonstrate that a participating NVFlare site runs an application only when its
exact client application ZIP has a trusted approval and passes the site's
existing NVFlare checks. Use the existing
[MONAI brain tumor segmentation example](monai_brats/README.md) as the workload.

The application-approval policy requires **one trusted `ScriptHashCredential`**
in the `Script` role. Use a local Guardian beside each NVFlare client and a
manually configured data asset DID per site. The researcher works in, or connects
to, a healthcare/research platform; application review is a separate role.

"One credential" means one hash approval per application presentation. Distinct
client ZIPs need their own approved digests and corresponding Script identities.
This does not mean one credential can approve every archive in a federation.
No additional data-use, affiliation, or researcher-approval policies are part of
this plan. Native NVFlare authentication and site controls still apply.

## Workflow

![Researcher, platform, review authority, Policy Fabric, and site enforcement workflow](assets/healthcare-research-script-hash-workflow.png)

[Editable SVG](assets/healthcare-research-script-hash-workflow.svg).
Gray/white identifies researcher, platform and review roles; NVIDIA green
identifies NVFlare; blue identifies Policy Fabric. Placement illustrates the
reference setup, not a production hosting or administrative-isolation guarantee.

1. **Prepare and freeze.** The researcher prepares a normal NVFlare Recipe.
   `PolicyJobPreparation.freeze()` signs and freezes each client application
   once, then measures its exact ZIP bytes with SHA-256. The platform preserves
   those artifacts throughout review and submission.
2. **Review and approve.** The review authority reviews the frozen artifact and
   issues a `ScriptHashCredential` to its Script identity, with
   `scriptHash = sha256:<64 lowercase hexadecimal characters>`. The credential
   approves the complete ZIP, including packaged configuration and signatures.
3. **Request authorization.** The installed Policy Fabric client presents the
   Script identity's credential to the policy associated with each site's data
   asset. The policy agent verifies the selected credential against its trusted
   issuer configuration. Successful authorization allows the token contract to
   issue a capability carrying the approved digest.
4. **Submit and distribute.** The platform attaches the capabilities to the same
   frozen export and submits it through the standard NVFlare admin API. The
   NVFlare server routes capabilities using registered asset DIDs and forwards
   the original client ZIP bytes.
5. **Verify at the site.** The NVFlare client performs the early job metadata
   checks. Before unpacking the application, it measures the received ZIP and
   sends that digest and the capability to its locally configured Guardian.
   The Guardian validates the capability and checks the digest match.
6. **Enforce and record.** An explicit matching allow, followed by native
   NVFlare checks, permits execution of the deployed application. A denial,
   mismatch, missing capability or Guardian error blocks it. Record the job
   outcome and execution evidence. The Guardian returns authorization; NVFlare
   runs the application against site-local data.

For review that takes place between export and submission, use the supported
two-stage path:

```text
Recipe export → freeze → external review and credential issuance
              → authorize the existing export → Session.submit_job()
```

Do not call `recipe.execute()` again after approval: a new export can change the
approved bytes. The example-local `PolicyProdEnv(before_submit=...)` remains
useful when approval can be completed inside the submission callback, including
the mock demos. It is not a stock NVFlare `ProdEnv` API. See the
[approval instructions](README.md#approve-the-exact-archive-before-submitting)
and [MONAI submission commands](monai_brats/README.md#use-an-existing-federation).

## Establish trust before submitting jobs

Policy Fabric does not trust a credential merely because it is named
`ScriptHashCredential`. The reference setup needs the following configuration:

- **Asset policy:** each site selects only the minimal script-hash approval
  policy for its data asset, with empty policy data (`{}`). The proposed template
  is `FL-INFERENCE-SCRIPT-HASH-APPROVAL`, introduced in
  [Policy Fabric PR #4](https://github.com/mlcommons/policy_fabric/pull/4).
- **Trusted review issuer:** the site's policy configuration registers the
  chosen review authority's issuer DID as trusted for `ScriptHashCredential`.
  Rego selects the exact credential to verify; the policy agent contract checks
  its signature and issuer trust. A positive Rego result alone is insufficient.
- **Guardian trust:** configure the asset's token/Guardian association and the
  Guardian's trusted token. The real Guardian must authenticate and decrypt the
  capability before accepting its operation. This is a separate trust check
  from approval of the review issuer.
- **Site binding:** configure the data asset DID in NVFlare's
  `client.site_config.asset_did` and configure that site's local Guardian
  endpoint. Authenticated registration transports the DID for routing; it does
  not prove ownership of the asset. Verify the association during manual setup.

The site configures these trust relationships in advance. The workflow then
enforces individual application approvals automatically, without adding a
manual site approval step for every job. The platform's submission identity
does not by itself grant authority to issue trusted hash credentials.

## Component responsibilities

| Role / framework | Responsibility and existing integration point |
| --- | --- |
| Researcher and platform | Prepare the Recipe, retain the frozen export, coordinate review, and submit through the standard NVFlare API. Install the Policy Fabric client in the submission environment. |
| Review authority | Review the exact ZIP and issue its `ScriptHashCredential` using Policy Fabric's issuer workflow. |
| MLCommons Policy Fabric | Resolve the asset and policy, verify trusted approval, issue the capability, and validate it at the Guardian. The bridge uses `PolicyFabricCapabilityProvider` and `InferenceGuardianActionRunner`. |
| NVFlare server | `PolicyRegistrationRouter` routes by registered asset DID; `FrozenAppJobManager` preserves the approved ZIP bytes. |
| NVFlare site | `PolicySecurityHandler` checks job metadata; `PolicyAppDeployer` measures bytes and calls `GuardianClient(mode="pdo")` before normal deployment. The site installs these plugins and controls the local endpoint. |

The Policy Fabric client currently reuses repository Python modules and needs
the configured PDO client environment; it is not a standalone stable SDK.
Policy evaluation and issuance run in Policy Fabric's services, separately from
NVFlare's server/client plugins. A shared development host is possible, but does
not make NVFlare the policy authority.

The local Guardian must be reachable through the NVFlare daemon's loopback
network namespace. Container port/network configuration therefore matters.
The upstream inference Guardian launcher also starts a toy FL client; deploying
the Guardian for this plan must connect it to NVFlare instead. The existing
`do_inference` operation is an authorization decision and also supports this
training workload; it neither trains the model nor returns dataset contents.

## Current implementation and evidence

| Area | Current status |
| --- | --- |
| NVFlare integration | Implemented on `feat/nvflare-integration`; documented baseline `ba27b81`, based on Policy Fabric `main@d1fddd7`. Framework-specific plugins remain example code. |
| MONAI workload and enforcement | Recorded H100 run on 2026-11-24 used NVFlare 2.9.1, two sites, real TLS, signed jobs and training. Approval, tampered ZIP, missing capability and unavailable Guardian cases passed with **mock issuance and mock Guardians**. |
| Real Policy Fabric interfaces | Client/Guardian adapters implemented and contract-tested with external services stubbed. This does not validate cryptographic trust. |
| Minimal approval policy | Proposed separately in [PR #4](https://github.com/mlcommons/policy_fabric/pull/4), open as of this update; not included in this integration branch. Rego tests do not exercise live PDO credential verification. |
| Complete trusted flow | **Pending:** real credential → live policy verification → encrypted capability → real local Guardian → NVFlare execution. |

See [validation evidence](VALIDATION.md#local-guardian-rerun--2026-11-24) for the
recorded runs. No new training or live Guardian run is implied by this plan.
The baseline above is the version validated by this example, not a claim that it
matches the latest upstream `main`.

## Work to complete the PoC

1. **Pin a compatible revision.** Bring the minimal policy into the integration
   environment through PR #4 or its accepted successor. Confirm compatibility
   with the selected Policy Fabric/PDO versions and record them before running.
2. **Prepare the development deployment.** Configure the review issuer, Script
   identities, two data assets, minimal policies, token trust and local real
   Guardians. Connect the Policy Fabric client and NVFlare plugins. Agree who
   supplies each service and performs the validation; this plan does not assign
   those tasks to a named person or institution.
3. **Connect review to the frozen export.** Use the existing freeze/authorize
   commands and issuer workflow. For this policy, configure each provider target
   with `wallets: {"Script": "<approved-archive-wallet-id>"}`; the generic example
   JSON also shows a `User` role, which this minimal policy does not require.
   Select only the intended hash approval in each Script presentation.
4. **Validate the real trust path.** First exercise the small NumPy workload to
   isolate service and authorization failures, then run the existing MONAI
   workload with real issuance and Guardians. The current self-contained
   harnesses explicitly select mocks and are not evidence for this step.
5. **Capture reproducible evidence.** Record versions, policy/trust configuration,
   approved and received digests, issuance outcomes, Guardian decisions, NVFlare
   job IDs, actual execution paths and training outputs. Keep keys, credentials,
   capability payloads and full run workspaces out of public artifacts.

### Acceptance checks

| Case | Required observation in the real flow |
| --- | --- |
| Trusted approval, unchanged ZIP | Capability issued; Guardian returns matching allow; native checks pass; MONAI training completes from the deployed application. |
| Missing approval or untrusted/invalid credential | Policy verification prevents capability issuance; the submission path does not proceed. |
| ZIP changed after approval | Guardian rejects the measured digest; the targeted site never starts the application. Re-sign the test submission so native signature failure does not mask the digest check. |
| Missing capability | NVFlare job authorization blocks the affected site before application execution. |
| Guardian unavailable or invalid response | Deployment fails closed at the affected site; no application execution. |

These checks demonstrate one minimal approval policy and its enforcement, not
additional governance scenarios. Test rejection before any site starts where a
federation-wide zero-execution result is required; per-site enforcement alone
does not guarantee atomic startup across a federation.

## Limits of the PoC

The hash covers each frozen **client application ZIP**, not the outer job's
deployment metadata, server application, local dataset, installed dependencies,
dynamic downloads or later model/task messages. Capabilities stay outside the
ZIP to avoid a circular hash. NVFlare plugins must measure the actual received
bytes and execute the deployed copy; this is not remote attestation or a sandbox.

A successful live run will establish the demonstrated approval path. Production
work still needs agreed service ownership, key management, credential/capability
lifetime and revocation behavior, replay handling and site runtime protections.
Those decisions remain outside this minimal PoC. The
[technical design](DESIGN.md) describes the existing integration interfaces and
the [hook proposal](NVFLARE_HOOK_PROPOSAL.md) describes potential NVFlare core
upstreaming.
