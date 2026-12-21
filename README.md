# Okta Non-Human Identity (NHI) — OAuth client credentials and proof-of-possession lab

Personal hands-on lab, 15 December 2026; standalone portfolio documentation prepared 21 December 2026. Not a production deployment.

This project demonstrates service-to-service access to Okta management resources using OAuth 2.0 client credentials, asymmetric client authentication, DPoP-bound access tokens, least-privilege scope/resource authorization, credential rotation and token revocation. The historical lab used a dedicated non-production Okta service application and authorized test identities. No public identity provider, workloads or production resources have been deployed by this repository.

**Status:** core Okta NHI tests were reported as executed by the lab owner. The original source scripts, raw capture, Terraform state and private cryptographic material are **not available for verification or included**; the report reconstructs the observed outcome summaries from earlier lab conversations, rather than inventing a runnable implementation or claiming a new live execution.

## Portfolio highlights

| Capability | Evidence available |
|---|---|
| OAuth client credentials and private-key JWT | DPoP token issued after nonce retry; 3600-second lifetime, okta.users.read |
| Proof-of-possession resource request | Authorized user-read HTTP 200 |
| Scope and role/resource boundaries | Unauthorized/restricted API HTTP 403; additional scope not granted HTTP 400 consent_required |
| DPoP proof validation | 7/7 and 6/6 reported regression batches including wrong method/URI, token hash, replay, stale/future timestamp, wrong key, tampered proof |
| Key rollover | New key/token/API HTTP 200; mismatched key and retired KID HTTP 401; existing V1 token remained usable in observed test |
| Revocation | Revoke HTTP 200; reused revoked token HTTP 401; fresh token restored access |
| Terraform service identities | Separate reported runtime validation 11/11 and inventory checks 4/4; original configuration not recovered |
| Workload/agentic identity, CI | Follow-up work, not represented as completed |

See [test matrix](test-matrix.csv), [execution and limitations](docs/lab-results.md), and [troubleshooting and enterprise design](docs/design-and-rca.md).

## Architecture

```mermaid
flowchart LR
  CLIENT["NHI service client"] -->|"client credentials + signed client assertion + DPoP proof"| AS["Okta org authorization server"]
  AS -->|"DPoP-bound access token"| CLIENT
  CLIENT -->|"DPoP token + fresh request proof"| API["Okta management API"]
  API --> RULES["Scope / admin role / assigned resources"]
  RULES --> ALLOW["Authorized read: 200"]
  RULES --> DENY["Unauthorized resource: 403"]
  CLIENT --> KEYS["Private key kept locally; public JWK registered"]
  AS --> LOG["Token and security event audit (future correlation)"]
  TF["Terraform service identity configuration"] -. "Separate historical runtime checks" .-> AS
```

## Key concept distinctions

- Client credentials authenticates a workload/client, not an interactive user. No end-user password or browser login belongs in this flow.
- Private-key JWT proves the client can sign with the registered credential; DPoP binds the token to proof-of-possession at the relevant request endpoint. They are separate controls.
- Scope grants and role/resource restrictions govern permitted API operations. A valid token is not a blanket grant.
- Credential rotation replaces client authentication keys. Token revocation is a separate operation. In the historical rotation test the earlier V1 token could still be used after retiring the old client key until it was separately revoked.
- A personal test application is not a production workload identity system. Kubernetes federation, workload attestation, continuous authorization and agent-specific delegation remain future work.

## Reproducing the lab responsibly

Use a dedicated authorized non-production Okta org and a dedicated service app with resource permissions limited to synthetic test objects. Confirm available DPoP and service app support in that org and review current official documentation before configuring it. Never use a production administrator or share a private key, client assertion, access token, DPoP proof, Terraform state file, user identity or tenant URL.

The original historical filenames were reported as `test_nhi.py`, `test_terraform_nhi_runtime.py`, `test_inventory_access.py`, `docs/DPoP_URI_RCA.md`, and `docs/TERRAFORM_NHI_RUNTIME.md`. These filenames establish provenance, not the presence of source code in this repository. Re-import those files only after inspecting and sanitizing them. This repository is a documented lab; it intentionally does not include speculative recreated source code.

### Suggested sequence

1. Create or select the dedicated service identity with approved scope and least-privilege role/resource assignment; securely register the public JWK and keep private keys local.
2. Obtain a token using the configured client authentication and DPoP proof. Follow the server's nonce challenge with a new valid proof.
3. Run a successful read against the provisioned synthetic resource.
4. Run deliberately invalid proofs and out-of-scope reads against the same lab, comparing status and error classification without logging credentials.
5. Rotate keys with an overlap, verify the new credential, retire the old key only after successful migration, verify rejection of the old credential, and test previously issued token behavior separately.
6. Revoke only the approved disposable lab token; confirm reuse is rejected and new authorized token works. Record status and error class, not token strings.
7. Verify intended Terraform service identities and their assigned roles/scopes separately; do not run apply from unreviewed code. Preserve a safe rollback and keep state private.
8. Capture sanitized timestamps and correlation evidence for future audit. Check all files before committing.

## Related portfolio

- [Multi-tenant federation, AD lifecycle and JWT resource isolation](https://github.com/mohaniam28-crypto/okta-multitenant-federation)
- [Okta IAM lifecycle automation (Salesforce and JML)](https://github.com/mohaniam28-crypto/okta-iam-lifecycle-automation)

## Roadmap — not executed here

- Recover and review original Python and Terraform scripts; run repeatable offline tests in CI.
- Structured System Log event correlation, key expiry alerting and credential inventory.
- Kubernetes workload identity and short-lived trust, issuer/audience validation and runtime policy.
- Agentic identity: delegated intent, least privilege tools, approval checkpoints, token isolation and audit.
- Claude-based defensive IAM/NHI assistants, starting with read-only inventory and reporting.

No new live Okta requests, credential changes or destructive actions were made to prepare this repository. See the detailed evidence and matrix for exact test distinctions.
