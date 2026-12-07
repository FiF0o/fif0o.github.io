---
title: Publishing council officer decisions
seo:
  slug: officer-decisions-publishing
  description: An edge-hosted service for drafting, approving and publishing a council’s officer decisions, built by one engineer with AI agents in 3.5 months.
date: 2026-08-01
---

**Publishing council officer decisions:**

[[toc]]

## Summary

A London local authority must publish the decisions its officers take, with a complete legal written record. Its democracy website ran on a legacy committee-management product.

As Technical Lead and Architect — the sole engineer, working with AI coding agents — I designed and delivered the first section of its replacement: officer decisions drafted and approved in Microsoft 365, then published for residents on a serverless edge platform.

---

## Problem

Publishing relied on a supplier-hosted product plus Word documents, email and manual review. The council wanted to reduce that reliance without losing approval evidence, auditability or the public record.

Every published decision needed a complete legal written record, and nothing from internal approvals — emails, approver names, comments, internal links — could reach the public copy.

---

## Solution

**At a glance**

- **Role:** Technical Lead and Architect, sole engineer with AI coding agents
- **Duration:** about 3.5 months, 2026
- **Team:** 1 engineer and AI agents; Power Platform and infrastructure partners
- **Sector:** Local government
- **Stack:** TypeScript, Hono, Cloudflare Workers, D1, R2, SharePoint and Power Automate, GOV.UK Frontend, GitHub Actions, OpenTofu

**Scale and volumetrics**

- Designed for 300 decisions a year, with headroom to 720 without redesign
- 500 requests an hour at peak, about 15,000 a month (estimates)
- Pages under 500 ms at p95 (target): 24–97 ms measured in local load tests on 10,000 decisions and 2,000 PDFs
- Spike test at 500 virtual users with 0% errors; the reader API held 322 ms p95 at about 1,200 times peak load
- 99.9% monthly availability target; recovery within 8 hours, data loss under 24 hours

Designed the architecture as a reviewable design bundle — 14 decision records, 2 API contracts, a threat model and runbooks — drafted by orchestrated AI architect agents and decided by me.

Split reading and writing into separate edge services: the reader is reachable only internally, ingestion only from the council network with a key, and data stays in the EU.

Made the legal written record mandatory at ingestion, rejecting incomplete records, and enforced a public allowlist so internal approval data never reaches residents.

Automated quality and security: about 320 tests with 98–100% line coverage, API contract tests, browser journeys with accessibility checks, dependency and static analysis, and a software bill of materials.

Proposed a path-by-path migration so the remaining legacy sections can move one at a time on the same web address.

## Outcome

First production release in December 2026, after 79 merged pull requests in about 3.5 months by one engineer working with AI agents.

**User experience:** 4 journeys — report writer, reviewer, resident search and resident decision page with PDF download; GOV.UK patterns, no sign-in for residents, a WCAG 2.2 AA target with zero automated accessibility violations.

**Business impact:** A running cost of about $69 a year for the platform, with no new Azure spend; the first step to retiring a legacy supplier; a reusable pattern for the remaining democracy services. Saving against the legacy contract: TBC.

---