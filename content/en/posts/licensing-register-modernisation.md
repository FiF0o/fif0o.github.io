---
title: Modernising a public licensing register
seo:
  slug: licensing-register-modernisation
  description: Replacing a council’s end-of-life licensing register with a fast, accessible public service on a serverless edge platform.
date: 2026-04-01
---

**Modernising a public licensing register:**

[[toc]]

## Summary

A London local authority has a legal duty to publish its premises licences and licensing applications online. Residents, businesses, the police and council staff use the register to check licences, their conditions and applications open for comment.

As Technical Lead and Solution Architect, I designed and built its replacement: a fast, accessible public service on a serverless edge platform, refreshed nightly from the council’s licensing data.

---

## Problem

The register ran on a content-management widget that was end-of-life and flagged for removal. It held about 30,500 records in a single 29-field table, with no responsive design, no filters and no API.

Pages were slow — 1.4 s to first byte, 14 render-blocking scripts and 1.5 MB of tag overhead — and the source data had gaps: 26% of applications referenced licences that did not exist.

---

## Solution

**At a glance**

- **Role:** Technical Lead and Solution Architect, lead engineer
- **Duration:** 7 months, 2026 (April–November)
- **Team:** lead engineer working with AI coding agents; data, platform, cyber and design partners
- **Sector:** Local government
- **Stack:** Next.js, React, TypeScript, Cloudflare Workers, D1, R2, Azure Container Apps Jobs, GitHub Actions, GOV.UK Frontend

**Scale and volumetrics**

- About 30,500 public records: 28,048 applications and 2,507 licences
- 122,193 rows loaded every night, swapped to live in one atomic step
- Sized for 7,800 page views a day and 10 times that (78,000), peaking at 4.3 requests a second
- Pages under 0.5 s at p95 (target): 335 ms measured on the deployed test environment, API p95 34 ms
- An edge page cache cuts database reads 15.6 times at peak traffic

Designed the architecture, then re-architected it mid-project from containers and a live database link to an edge-first design: public requests never reach internal systems, and the running cost fell.

Built a nightly ingestion job that loads only approved fields, quarantines bad rows, records every run and switches data in atomically.

Rebuilt search with full-text indexing and filters by status, type and ward, and made detail pages readable — one opening-hours table instead of 14 lines.

Hardened the edge with firewall rules and rate limiting; scanner probes had been about 36% of requests.

Delivered with AI coding agents behind strict quality gates: about 1,180 unit tests, 105 browser tests, API contract tests, and static, dependency and dynamic security scans in CI.

## Outcome

Delivered in about 80 pull requests over 7 months. Nightly production data loads run since November 2026; the public launch follows final security sign-off and the domain switch-over.

**User experience:** Responsive, accessible pages on GOV.UK patterns (WCAG 2.2 AA target), search and filters where there were none, plain-English detail pages and a clear route to comment on applications — 75–138 KB of HTML per page instead of megabytes of scripts.

**Business impact:** Removes the dependency on an end-of-life platform; estimated running cost of about £13 a month per environment, against £30–140 for the first design; only approved data leaves internal systems; designed to extend to other council registers such as parking, planning and building control.

---