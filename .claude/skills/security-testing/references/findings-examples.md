# Finding & report examples

Terse, evidence-backed. Group by severity. Quote only the decisive line of tool output.

## Example — critical

```
[CRITICAL] Cross-tenant IDOR on GET /api/invoices/{id}
  where:  app/api/invoices.py:42 — query filters by id only, no org_id
  exploit: authenticated user of org B sends org A's invoice id → 200 + full body
  proof:  curl -H "Authorization: Bearer <orgB>" .../invoices/<orgA_id> → 200
  fix:    add .where(Invoice.org_id == current_org.id); return 404 on miss
  regression: tests/api/test_invoices.py::test_cross_tenant_returns_404
```

## Example — high

```
[HIGH] JWT accepted with alg=none
  where:  app/core/security.py:18 — decode() without algorithms=[...]
  exploit: forge token with "alg":"none" and admin role → full admin access
  proof:  pytest tests/security/test_jwt.py::test_alg_none_rejected (currently FAILS)
  fix:    jwt.decode(token, key, algorithms=["HS256"])
```

## Example — medium

```
[MEDIUM] Secrets scanner hit in git history (not working tree)
  where:  commit a1b2c3 — .env.production committed 2025-08-14
  impact: DB password + JWT secret exposed to anyone with repo access (incl. clones)
  fix:    rotate both secrets; purge from history (git filter-repo); add pre-commit hook
```

## Example — accepted risk (documented, not ignored)

```
[ACCEPTED 2026-10-15] TLS 1.0 still enabled on legacy partner endpoint
  why:    vendor only supports 1.0; migration scheduled
  revisit: re-check at vendor's 2026-Q1 deprecation
  owner:  <name>
```

## Gate output

```
Security pass — GO
  SCA:        clean (pip-audit, 0 high/crit)
  SAST:       clean (semgrep, 2 low, accepted)
  secrets:    clean
  container:  clean, non-root verified
  infra:      only 80/443 reachable (host scan)
  live:       18/18 access-control cases pass; injection/SSRF/webhook pass
  open:       0 high, 0 critical
```

or

```
Security pass — BLOCKED
  open critical: 1 (cross-tenant IDOR, above)  → fix required before promotion
```
