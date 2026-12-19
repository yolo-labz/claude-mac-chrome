# tests/vendor

Third-party code used only by the test harness. The skill has no runtime dependencies.

| Field | Value |
|---|---|
| File | `happy-dom.mjs` |
| Upstream | https://github.com/capricorn86/happy-dom |
| Version | 15.11.7 |
| SHA-256 | `9be010d88b28fe2943b536acd13dd7e9d86cb993e9cf11b8ac8b6a4c6e36af2a` |
| Bundled | 11/04/2026 with esbuild 0.28.0 (command in `../VENDOR-MANIFEST.json`) |
| Why vendored | Offline, byte-reproducible DOM for the safety-check unit tests (`../VENDOR-POLICY.md`) |

The bundle is rebuilt and compared byte for byte in CI (`reproducibility.yml`), and
`../VENDOR-POLICY.md` forbids inline patches.

## CodeQL

CodeQL skips this directory (`.github/codeql/codeql-config.yml`, referenced by
`.github/workflows/codeql.yml`). The 9 high and 1 medium alerts there come from upstream
code (`js/redos`, `js/incomplete-url-scheme-check`, `js/bad-tag-filter`,
`js/prototype-pollution-utility`). The exclusion is not a fix of those upstream findings.
Upgrade path: refresh happy-dom through the ceremony in `../VENDOR-POLICY.md`.
`osv-scan.yml` still watches the bundle for known CVEs, and Sonar excludes it the same way.
