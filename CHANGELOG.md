# Changelog

## 1.0.4 - 2026-12-18

- Development and build dependencies moved to fixed releases: `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 4).

## 1.0.3 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## 1.0.0 — 2026-09-29

- Publish the preserved setimmediate 1.0.5 implementation under `@stackline/setimmediate`.
- Retain the original API, license, contributors and runtime requirements.
- Replace obsolete development runners with maintained Mocha and Puppeteer Core; retain upstream behavior tests and add isolated-VM, installed-tarball and real-Chromium checks.
- Add source attribution, issue review, CI/CodeQL and exact-artifact provenance/release verification.
