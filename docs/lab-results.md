# Historical execution results and provenance — 15 December 2026

This report is based on historical user-pasted summaries retrieved from earlier Okta NHI lab conversations. Values have been generalized. Raw logs and original scripts were not re-retrieved, so **REPORTED_PASS** means the historical observed outcome was reported by the user, not a fresh independent test. **PARTIAL** means an outcome summary exists without a full per-case trace. **NOT_RUN** means unexecuted or not evidenced in this scope. Reported multi-case totals overlap, and cannot be summed as unique live tests.

## Client credentials, asymmetric authentication and scoped API access

Historical user output:
- An org-AS service-app token request with private-key JWT and DPoP succeeded after a nonce challenge. HTTP 200, token type DPoP, scope okta.users.read, expires_in 3600.
- A permitted user-read returned HTTP 200 with one visible user in that particular constrained test.
- Missing DPoP proof returned HTTP 400.
- Request for ungranted okta.users.manage returned HTTP 400 consent_required.
- Expired client assertion and wrong-client-signing-key assertion returned HTTP 401 invalid_client.

## DPoP proof regressions

Two historical runs reported 7/7 and 6/6. Examples from first run: authorized proof 200; missing proof 400; wrong method 400; wrong URI 400; invalid access-token hash 400; first use of replay-test proof 200 and reuse 400. Second run: valid 200; wrong proof key 400; stale timestamp (-3600s) 400; future timestamp (+3600s) 400; tampered signature 400; recovery after invalid proof 200.

HTTP outcomes are observations of this lab, not guaranteed responses in every identity platform or implementation. These tests are separate from an expired OAuth client assertion.

## Client key rotation and token revocation

The later December 15 historical transcript reports:
- New V2 credential issued token and authorized resource request HTTP 200.
- Mismatched key/KID HTTP 401.
- After retirement of V1 client key, old-key authentication HTTP 401 (invalid kid); new V2 access still HTTP 200.
- Previously issued V1 access token remained usable for an authorized request (HTTP 200). Rotating the client credential did not by itself establish token revocation.
- Revocation HTTP 200, subsequent revoked-token reuse HTTP 401, repeated revoke HTTP 200, fresh-token recovery HTTP 200.

This establishes observed behavior of the tested key and tokens only, not a general zero-downtime SLA or proof that every issued token is revoked on key removal. Do not publish actual KIDs, keys, token strings or token IDs.

## Terraform service identity runtime

A separate historical user-reported runtime batch was 11/11 PASS: invalid client key or KID HTTP 401, missing DPoP HTTP 400, authorized assigned app HTTP 200, unauthorized app/users/groups/logs HTTP 403. An inventory validation was reported 4/4. Earlier runtime notes also reported activity across four apps, an inventory response containing 11 apps, and unauthorized users/groups/logs 403. Different inventory counts reflect differing scope and cannot be treated as one flat dataset. Exact original Terraform source, per-case test listing and state are not available for verification; no new Terraform apply was performed and no configuration files are fabricated here.

## Source boundary

- The preceding numbers were recovered from historical user-reported execution messages for the December 15 Okta NHI lab. Some earlier planning materials described the same controls before their execution. Only later reported results are used here.
- A separate December 10 M2M OAuth simulation had an 18-case **offline** test suite and live attempts returning HTTP 400. It is not combined with the NHI live test totals.
- A separate AWS Terraform, STS role chaining and cleanup lab also exists. Those results do not establish Okta service identity coverage and are deliberately excluded from this repo.
- Original filenames mentioned in past work: test_nhi.py, test_terraform_nhi_runtime.py, test_inventory_access.py and documentation filenames. Source not recovered here.
- System Log audit correlation, credential expiry monitoring, Kubernetes integration, and full multi-tenant NHI/agent delegation remain pending.

See the [test matrix](../test-matrix.csv) for atomic observations and limitations.
