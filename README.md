# Context Radar

[![Status](https://img.shields.io/badge/status-prototype-blue)](#proof-of-concept--enterprise-customization-readiness)
[![Platform](https://img.shields.io/badge/platform-Atlassian%20Forge-0052CC)](https://developer.atlassian.com/platform/forge/)

Context Radar is a Jira Cloud Forge app concept that evaluates whether a work item contains enough delivery context for a team to assess its readiness. The current repository contains the privacy/terms landing page; this README documents the intended product boundary and the verified repository state.

## Problem and proposed solution

Work items can reach a release with missing descriptions, ownership, estimates, dates, links, or acceptance context. Context Radar is intended to surface those gaps as a decision-support signal, not to certify that work is safe to ship.

## Current scope

- Jira Cloud work-item context scoring is described by the app's published policy page.
- An optional user-triggered context brief comment is described in that policy.
- The repository root currently contains the policy/terms page and no application source or Forge manifest.
- No live installation, production deployment, or operational service is claimed by this repository snapshot.

## Conceptual architecture

```mermaid
flowchart TD
  U[Authorized Jira user] --> F[Future Forge app UI]
  F --> J[Jira Cloud APIs]
  J --> S[Context completeness checks]
  S --> R[Readiness signal and explanation]
  R --> U
  U -->|Explicit action only| C[Optional Jira comment]
```

This is a conceptual boundary, not evidence of an implemented runtime in this repository.

## Quick start

The current tree does not contain a Forge app manifest or source code, so there is no application build or deployment command yet. The policy page can be previewed by opening `index.html` locally or through GitHub Pages if Pages is configured.

## Privacy and permissions

The existing policy page describes reading Jira issue fields and writing a comment only after a user action. Before any implementation or marketplace release, verify those statements against the actual Forge scopes, storage behavior, logging, telemetry, and deployed code. Request the minimum scopes and do not claim data is never stored unless the runtime and platform configuration prove it.

## Verification and next steps

- [x] Privacy policy and terms page exists.
- [ ] Forge manifest and application source.
- [ ] Permission/scope review against implementation.
- [ ] Automated tests for scoring and authorization boundaries.
- [ ] Accessibility and Jira Cloud compatibility checks.
- [ ] Deployment and installation evidence.

## Proof of Concept & Enterprise Customization Readiness

**Status: Documentation / policy-page prototype; not a verified working Forge application.**

The design can be extended with configurable scoring rules, explainable findings, and enterprise-specific workflows after the runtime, permissions, and data handling are implemented and tested.

## Change log

- 2026-11-28 — Added repository documentation based on the current root tree and existing policy page.

## Intellectual Property & Authorship

Project attribution: **Aly Hussein Zopair (علي حسين زبير ALY HUSSEIN ZOPAIR)**.

No root software license is present. This README does not grant permission to copy, modify, distribute, or commercially use the source. Third-party platform names and marks remain with their respective owners.
