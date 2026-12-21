# L3 troubleshooting and interview design notes

## Observed URI mismatch root cause

The previous lab reported a specific DPoP resource-URI inconsistency: a user ID and raw username resource request returned HTTP 200, while an equivalent URL-encoded username request returned HTTP 400 with proof validation. The historical RCA records a correction in test_nhi.py and documentation titled DPoP_URI_RCA.md. The exact source revision was not recovered; do not generalize that encoded usernames must always fail. For an isolated lab, compare the actual request method/URI and the proof's corresponding claims according to the specification and service, then prefer a stable resource identifier and correctly constructed request URL/proof. Never loosen proof validation to work around a mismatch.

## Troubleshooting order

| Symptom | Check |
|---|---|
| Token issuance fails | Intended issuer, exact registered client, key/KID correspondence, assertion validity, nonce challenge, configured scopes |
| Proof invalid on resource call | DPoP proof signature/key, method, target URI, fresh jti, iat and access-token hash; compare actual request and expected proof |
| HTTP 403 for valid token | Scope, roles, assigned resources, intended app/user target; distinguish authentication failure from authorization denial |
| Old key rejected after rotation | Key registration/retirement and client assertion; independently check previously issued token behavior |
| Reused revoked token rejected | Record online API result and verify fresh authorized token works; avoid assuming local/offline validation sees all revocations |
| Inventory discrepancies | Verify pagination and role/resource constraints; do not generalize results from one service identity to another |

## Enterprise extension (design, not implementation)

Use distinct named service identities per workload/environment; separate deployment credentials from runtime credentials; enforce least privilege; keep private keys in approved key management, expire/review them and rotate with overlap; never commit token strings or state; correlate identity and API logs to approved business purpose; alert on unusual grants and failed proof; require explicit review for new privileged identities or scope grants.

For future agentic identity, define each agent's purpose, allowed resources, bounded token lifetime, identity provenance and approval gates. Begin with read-only inventory and System Log monitoring, no unattended privileged IAM mutations. Validate authorized versus unauthorized tool usage and revoked tokens before moving to write automation. This is a planned architecture, not an existing deployed agent.

## Interview discussion

- Client assertion authentication versus resource proof of possession.
- Authentication success does not imply user/resource permission.
- Replay, skew, wrong method/URI, wrong key and token hash negative tests.
- Rotating an authentication credential versus revoking an issued access token.
- Terraform declarative configuration versus runtime evidence.
- Why a service identity is not automatically a workload-attested identity or an agent identity.
- Why lab results are not production SLA, audit or compliance evidence.

## Reference pointers

Consult current official documentation when adapting or reproducing the lab:
- [OAuth 2.0 client credentials](https://www.rfc-editor.org/rfc/rfc6749)
- [JWT client authentication](https://www.rfc-editor.org/rfc/rfc7523)
- [DPoP specification](https://www.rfc-editor.org/rfc/rfc9449)
- [OAuth token revocation](https://www.rfc-editor.org/rfc/rfc7009)
- [Okta developer documentation](https://developer.okta.com/docs/)
- [Okta Terraform provider](https://github.com/okta/terraform-provider-okta)
