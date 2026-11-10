---
name: security-testing
description: Runs the security-testing pass on a project — SCA, SAST, secrets scan, container scan, infra/config review, and live attack tests (IDOR, injection, SSRF, webhook forgery) mapped to OWASP Top 10:2025 — with severity reporting and a go/no-go gate. Enable whenever the user says "security test", "pentest", "audit sécurité", "tester la sécurité", "vulnérabilités", "scan", "SAST", "SCA", "Trivy", "Semgrep", "OWASP", before promoting to production, or after adding auth / payment / webhook / upload / dependency code. Also run before acting on a security finding in the `code-freeze` skill.
---

# Security Testing

An attack/verify pass, not a build-time rule. Security *baseline* (how to write safe code) lives in the `project-genesis` skill; this skill is how you **prove** it holds.

## When to run

- Before every production promotion (mandatory).
- After any change to auth, permissions, payments, webhooks, uploads, or dependencies.
- On explicit request ("audit", "pentest", "scan", "tester la sécurité").
- Before fixing a suspected vulnerability (to confirm it's real).

## Scope rules

- **Only test systems the user owns.** Never scan a third party.
- Prefer the cheapest tool that proves the point; report what you actually ran.
- If a scanner isn't installed or can't run, **say so explicitly** — never imply a clean result you didn't get.

## The six categories

1. **SCA — dependencies.** `pip-audit` / `npm audit` / `trivy fs` on manifests. Report vulnerable direct + transitive packages, severity, and whether a fix is available.
2. **SAST — source.** Semgrep (or equivalent) + manual review of the risky spots: auth logic, ID filters, raw SQL, JWT/crypto, deserialization, outbound calls, file paths.
3. **Secrets scan.** A secrets scanner + `git log`/history + working-tree grep. Any hit is high/critical — report location, and whether it's in history (rotation needed).
4. **Container scan.** `trivy image` + config scan. Verify the container runs **non-root**, images are pinned by digest, no dev tooling baked in.
5. **Infra/config review.** Exposed ports on the **host** (only 80/443 should be reachable), TLS, security headers, CORS, WAF, debug endpoints off in prod, datastores not publicly bound.
6. **Live attack tests.** Against a running instance you own:
   - **IDOR / access control:** every by-id / list / export endpoint — unauth, wrong role, and cross-tenant (must be 404).
   - **Token tampering:** altered JWT, alg confusion, expired, revoked.
   - **Injection:** `' OR 1=1--`, `<script>`, CSV-injection payloads on every field that's echoed or exported.
   - **SSRF:** URLs pointing at private/loopback/metadata IPs; re-check after redirects.
   - **Webhook forgery/replay:** bad/missing signature, replayed body.
   - **Business abuse:** quota bypass, negative amounts, race on counters.

## OWASP Top 10:2025 mapping

| # | Category | Proof required |
|---|----------|----------------|
| A01 | Broken access control | Per-route unauth / wrong-role / cross-tenant (→404) tests |
| A02 | Security misconfiguration | Header/config check on deployed URL; no debug/docs/`*`-CORS/default secrets in prod |
| A03 | Software supply chain | CI SCA failing on high/critical; actions pinned by SHA; images by digest |
| A04 | Cryptographic failures | Hash-not-encrypt test; raw-row-is-ciphertext test; secrets scan clean |
| A05 | Injection | `' OR 1=1--`, `<script>`, CSV payloads rejected or inert |
| A06 | Insecure design | Threat model + at least one abuse case encoded as a test |
| A07 | Authentication failures | Lockout, token-reuse, session-invalidation tests |
| A08 | Software/data integrity failures | Unsigned webhook refused; disguised upload rejected; CSRF on cookie mutations |
| A09 | Logging & alerting failures | Security events logged; secrets never logged; alerts wired |
| A10 | Mishandling of exceptional conditions | Forced error in a permission check denies (fail closed); correlation ID; size/pagination limits |

An **applicable** category with no covering test means the work is not done.

## Reporting

For every finding:

- **Severity** (critical / high / medium / low) — based on exploitability + impact, not just the scanner label.
- **Location** `file:line` or the exact request.
- **Exploit path** — how it's actually reached.
- **Fix** — the concrete change.
- **Evidence** — the command/output that proves it.

Keep it terse; group by severity. Don't dump raw scanner output — quote the decisive lines.

## Gate

- **Any open high/critical finding blocks promotion.** No exceptions without a documented accepted-risk entry (dated, with a revisit trigger).
- Verdict is **GO** or **BLOCKED** — never a partial pass.
- A failed item becomes the next work unit.

## After the pass

- Fix vulnerabilities with minimal diffs (see `code-freeze`).
- Add a regression test for each fixed finding so it can't silently return.
- Update `SECURITY_CHECKLIST.md` (when present) with the result and any accepted risks.

See `references/findings-examples.md` for finding/report examples.
