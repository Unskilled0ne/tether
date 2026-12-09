> **Moved.** This guard is now `tether` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# tether

**A redirect validator that proves — in CI — it keeps `?next=` targets on-site and blocks every off-site bypass.**

Open redirect turns a trusted link into a phishing launcher: a URL on *your*
domain that bounces the victim to `https://evil.example`. `tether` validates the
target first, and proves both directions on every push — legitimate on-site
destinations pass through, every off-site and dangerous-scheme bypass falls back
to a safe default.

```
?next=/dashboard                 ─► /dashboard                 → ALLOW
?next=https://app.corp/home      ─► https://app.corp/home       → ALLOW (allowlisted host)
?next=https://evil.example       ─► /                           → BLOCK
?next=//evil.example             ─► /                           → BLOCK (scheme-relative)
?next=/\evil.example             ─► /                           → BLOCK (backslash trick)
?next=javascript:…  /  data:…    ─► /                           → BLOCK (dangerous scheme)
?next=http://app.corp@evil…      ─► /                           → BLOCK (userinfo trick)
?next=https://app.corp.evil…     ─► /                           → BLOCK (look-alike suffix)
```

## How it works

[`tether.py`](tether.py) — `safe_redirect(target, allowed_hosts, default)`:

- Folds backslashes to forward slashes before analysis (browsers treat `\` like
  `/`), and rejects control/whitespace characters that can smuggle a scheme.
- **Relative path:** accepted only if it starts with a single `/` (so `//host`
  and `/\host` are refused).
- **Absolute URL:** accepted only if the scheme is `http`/`https` **and** the
  host is an exact allowlist match. `urlsplit().hostname` strips userinfo, so
  `http://app.corp@evil.example` is correctly read as host `evil.example` and
  refused; suffix look-alikes like `app.corp.evil.example` never match.
- Anything else returns the caller's default (e.g. `/`).

Allowlisting the destination — rather than trying to blocklist bad ones — is
what makes this robust.

## Run it

Requires Docker.

```bash
bash tests/run_redirect.sh
```

Expected tail:

```
 tether open redirect: 15 passed, 0 failed
```

## Layout

```
tether.py             safe_redirect(target, allowed_hosts, default)
tests/test_tether.py  the two-way proof (10 bypasses blocked, 5 legit targets allowed)
tests/run_redirect.sh runs it in a pinned Python image
.github/workflows/    CI: the open-redirect proof + shellcheck
```

## Limits (what this does and does not prove)

- **Prefer relative targets end to end.** The safest redirect never leaves the
  site; the allowlist exists for the genuine cross-property case. Keep the
  allowlist small and exact — no wildcard suffixes.
- **Validate before you trust, not after.** This checks the *target string*; it
  assumes your framework hands you the already-decoded value. Decode once,
  validate, then redirect — re-encoding or double-decoding afterwards can
  reintroduce a bypass.
- **It does not cover meta-refresh / JS `location` sinks.** The same allow rule
  must gate any place a URL drives navigation, not only HTTP 3xx `Location`.
- **Host comparison is exact and case-folded by `urlsplit`.** Internationalised
  domains should be compared in their normalised (punycode) form; if you accept
  IDNs, normalise both sides first.

## License

MIT — see [LICENSE](LICENSE).
