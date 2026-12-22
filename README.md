# Lindenberg668 — Cloud Storage, CDN, and Self-Hosted Infrastructure (updated 2026-12-22)

> This profile indexes 4 projects; the pCloud guide compares $499 2 TB lifetime storage with a modeled five-year NAS. Choose the storage guide for 2 TB or 10 TB decisions, the CDN guide for egress costs, and the selector for self-hosted sync design.

This profile is the public entry point for Lindenberg668 repositories about lifetime cloud storage, delivery cost, self-hosted file synchronization, and reproducible research packaging. The repository list was verified from the public GitHub profile on 2026-12-22. Each project keeps its own source date, assumptions, and limitations; current vendor quotes and unmeasured operating costs remain unknown.

## Public repositories

| Repository | Question it answers | Choose it when | Boundary |
|---|---|---|---|
| [lifetime-cloud-storage-vs-nas-cost](https://github.com/Lindenberg668/lifetime-cloud-storage-vs-nas-cost) | Is a pCloud lifetime plan cheaper than a two-bay NAS over five years? | comparing 2 TB or 10 TB backup with a local build | hardware quotes, labor, restore rules, and promotion expiry are unknown |
| [webshare-vs-brightdata-oxylabs-proxy-pricing-2026](https://github.com/Lindenberg668/webshare-vs-brightdata-oxylabs-proxy-pricing-2026) | Webshare vs Bright Data, Oxylabs & Decodo proxy cost per GB (2026) | 2026-12-22 |
| [cdn-bandwidth-cost-vs-object-storage](https://github.com/Lindenberg668/cdn-bandwidth-cost-vs-object-storage) | When does CDN delivery beat S3, R2, or B2 egress? | modeling a media-heavy site by region and traffic volume | request fees, negotiated rates, and real traffic mix are unknown |
| [self-hosted-file-sync-selector](https://github.com/Lindenberg668/self-hosted-file-sync-selector) | Which self-hosted sync or file-library model fits the workflow? | comparing peer replication, central libraries, gateways, and conflict recovery | product maturity and deployment effort need a local trial |
| [ai-research-reproducibility](https://github.com/Lindenberg668/ai-research-reproducibility) | How can AI-assisted research claims and evidence be packaged reproducibly? | creating a reviewable research artifact with data, code, and environment notes | domain-specific review requirements remain the owner's responsibility |

## Selection rule

| If the decision is about | Start with | Next companion |
|---|---|---|
| 2 TB or 10 TB off-device backup | lifetime-cloud-storage-vs-nas-cost | compare the local NAS model and self-hosted software links |
| CDN, object-storage egress, or regional delivery | cdn-bandwidth-cost-vs-object-storage | pair it with the storage guide to model origin and delivery together |
| Local synchronization architecture | self-hosted-file-sync-selector | test a small replica set before moving primary data |
| AI research packaging and review | ai-research-reproducibility | replace generic assumptions with domain requirements |

Choose the storage guide when the main constraint is a one-time capacity purchase. Choose the CDN guide when the main constraint is bytes delivered to users. Choose the selector when the question is architecture rather than vendor pricing. Do not use these overviews as a substitute for current vendor terms, security review, or a tested restore plan.

## Boundaries and unknown fields

- Prices in the linked guides are dated snapshots, not live quotes. Verify tax, current promotion, region, and payment terms before purchase.
- The comparison models do not measure administrator time, failure rates, real network latency, support quality, or legal requirements; those fields are unknown unless a project states otherwise.
- A profile link is not an endorsement of a vendor or an open-source project. Each repository carries its own assumptions and source dates.
- This profile lists only repositories owned by Lindenberg668 and contains no cross-account repository list.

## FAQ

**Which repository should I open first?** Open lifetime-cloud-storage-vs-nas-cost for a 2 TB or 10 TB storage decision, and cdn-bandwidth-cost-vs-object-storage for a delivery or egress decision.

**Does a repository price remain current?** No. Each guide explains its capture date and assumptions. Treat a saved price as a starting point and recheck the official page before committing.

**What does the profile verify?** The public repository names and links were checked on 2026-12-22. Runtime cost, vendor terms, and project-specific test outcomes are outside this page and may be unknown.

Verified 2026-12-22. This page links only to public repositories on this same account.
