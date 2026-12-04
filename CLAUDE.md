# Tinzshop — Agent Instructions

Tinzshop is an online shop for games, consoles and IT equipment: a storefront,
a staff back office, and a game news section in one bilingual Thai/English
site, priced in Thai baht, selling and shipping within Thailand only. The one
source for what it must do is `docs/reference/client-summary-th.md`.

## Current state

**Phase 1 — planning documentation, plus plan 010's code (the Shopee
catalogue mirror), plan 011's code (the landing page and product page) and
plan 012's code (the news tables, the import from the old WordPress site and
the news pages) and plan 013's code (the product listing page and a mock
category assignment) and plan 014's code (customer authentication with Amazon
Cognito; its manual checks are still to be run) and plan 015's code (the
restyle of those pages to the owner's new design in `tinzshop-redesign/`) and plan 016's code (staff roles and the back office: a role and a block on every customer account, the permission tables, the back-office pages and the staff news editor) and plan 017's code (news image upload to Amazon S3 in `ap-southeast-7`: the image button and the cover image in the staff news editor). No other application code exists yet.**

**The stack is decided.** Next.js (App Router), TypeScript, PostgreSQL and
Prisma, as one route-grouped application, with the commerce domain written
in-house — `docs/adr/ADR-0001-backend-approach.md`, Accepted. Build to it; do
not re-litigate it, and do not introduce a second framework, ORM or database.

**Hosting is AWS** — `docs/adr/ADR-0004-aws-hosting-and-environments.md`,
which supersedes ADR-0002. PROD is `tinzshop.com` and DEV is `dev.tinzshop.com`.
Feature branches merge into `develop`, which deploys to DEV; `develop` merges
into `main` once DEV passes, which deploys to PROD. File storage is Amazon S3 in
`ap-southeast-7` (D-274 to D-276, the storage part of Q-063); which other AWS
services is still open (Q-063): write no other infrastructure code until it is
answered, and keep domain code off provider SDKs (D-050).

**The client has confirmed the requirements (Q-001, 2026-09-13).** Every
`REQ-0NN` in `docs/02-scope-and-phases.md` not individually marked REMOVED is
CONFIRMED, not PROPOSED. 70 open questions are on record —
see `docs/13-open-questions.md` for the full record: 44 RESOLVED, 7 PARTIALLY
RESOLVED, 19 still genuinely UNRESOLVED (most waiting on a BigSeller
data-inspection session, the Shopee live go-live, Shopee's API call limit, or
the choice of AWS services). Total budget is 100,000 THB, delivered in four
payment stages due 2026-12-15, 2027-01-12, 2027-02-09 and 2027-03-02 —
`docs/02-scope-and-phases.md#schedule-and-budget` (D-193) — each accepted
against its UAT checklist in `docs/15-acceptance-criteria.md`. The MOU that
commits to it is pending the client's signature. Only *our own* engineering decisions in
`docs/11-decisions.md` are Accepted in the strict ADR sense; treat both that
register and the RESOLVED rows in `docs/13-open-questions.md` as build-to.

**The MOU is the baseline (D-288).** It is `docs/reference/mou-th.pdf` (Thai,
version 2). It is the source of truth for what each stage delivers, its date
and its UAT checklist (appendix ก). **When asked for progress, report it
against the MOU first**: each stage and each of its UAT items, done or not,
then the plans. Where the docs differ from it, see *Where the MOU and these
docs differ* in `docs/02-scope-and-phases.md` and say so in the report.

**Implementation is unblocked for plans 010, 011, 012, 013, 014, 015, 016 and 017 only** (the Shopee catalogue
mirror — `docs/plans/010-shopee-catalogue-mirror.md`; the landing page and
product page built from it — `docs/plans/011-landing-page-from-mirror.md`, D-117;
the news tables, import and pages — `docs/plans/012-news-import-and-pages.md`, D-125 to D-140; the product listing page, the product page's move to `/product/{id}/detail` and the mock categories — `docs/plans/013-product-listing-page.md`, D-142 to D-151; customer registration and sign-in through Amazon Cognito, with Google sign-in, and sign-in required for the product pages — `docs/plans/014-customer-authentication.md`, D-152 to D-177, ADR-0003; the storefront restyle to `tinzshop-redesign/` — `docs/plans/015-storefront-redesign.md`, D-210 to D-223; staff roles and the back office — `docs/plans/016-staff-roles-and-back-office.md`, D-229 to D-273; news image upload to Amazon S3 — `docs/plans/017-news-image-upload.md`, D-274 to D-280),
plan 010 on the project owner's
approval of 2026-10-26 (`docs/superpowers/specs/2026-10-26-shopee-catalogue-mirror-database-design.md`,
§2 *Authority*). Shopee is the master for the catalogue (D-094), so options and
SKUs are stored as Shopee holds them and Q-013 and Q-014 no longer block that
plan. Plan 002 is superseded in part by plan 010; its staff authentication and
role scope is unchanged. Plan 011 is on the project owner's request of 2026-10-28. Plan 012 is on the
project owner's decisions of 2026-10-29
(`docs/superpowers/specs/2026-10-29-news-import-and-pages-design.md`, §2). Plan 013 is on the
project owner's request of 2026-10-29. Plan 014 is on the project owner's
decisions of 2026-11-03 and approval of 2026-11-04
(`docs/superpowers/specs/2026-11-03-customer-authentication-design.md`, §2); its
Cognito dev-pool checks 3 to 6 (Task 2) were moved to the plan's manual test checklist (check 7 became moot under ruling R1)
on 2026-11-11. Plan 015 is on the project owner's request of 2026-11-12
(`docs/plans/015-storefront-redesign.md`); it changes how existing pages look, not what they do. Plan 016 is on the project owner's decisions and approval of 2026-11-14
(`docs/superpowers/specs/2026-11-14-staff-roles-and-back-office-design.md`, §2); staff sign up like customers, the Top-level Admin sets roles, and REQ-032's second factor is dropped (D-232). Plan 017 is on the project owner's storage
decisions of 2026-11-18 (D-274 to D-276) and approval of 2026-11-18 with no changes; file storage is Amazon S3 in
`ap-southeast-7`, the one part of Q-063 it answers, and only `src/server/adapters/s3/` imports its SDK. Build only what
plans 010 to 017 describe — do not scaffold the rest of the application to
get ahead of the other plans. K-Payment is the
**sole** payment method (bank transfer and standalone PromptPay are removed),
and website orders never change stock — staff adjust stock in BigSeller by
hand from an admin list (D-096, which supersedes D-068; see also D-072).

## Hard rules

1. **Never read or open `.env`.** Never print, echo, cat or copy its contents. `.env.example` holds placeholders only and is the file to edit if a variable needs documenting.
2. **Never commit a secret.** No key, password, token, credential or real account identifier goes into any file in this repository, including documentation and commit messages.
3. **Check `docs/12-glossary.md` before naming anything.** Table, field, type, route, variable, file. If the concept is not there, add it there in the same change rather than inventing a local name.
4. **Before creating a new file, search the repository for the concept first** and extend what already exists. Two developers with two agents will otherwise produce two implementations of the same idea under two names.
5. **Do not invent facts.** If the source does not say it, it is not true. Requirements, scope, dates, costs, business rules, API details and integration capabilities are all subject to this.
6. **Do not resolve ambiguity yourself.** Record it in `docs/13-open-questions.md` in the existing format and leave it UNRESOLVED. A contradiction in the source is a question, not a puzzle to solve.
7. **Treat inline Thai notes in the source as meeting notes, not requirements.** They belong under "Client discussion notes" and must never be promoted into scope or implementation instructions.
8. **Never edit `docs/reference/client-summary-th.md` or `docs/reference/mou-th.pdf`.** The first is the client's document, the second the agreement (D-288).
9. **An Accepted ADR is never edited.** Supersede it with a new one.
10. **Respect file ownership.** Read `docs/09-coding-guidelines.md` Part 2 before editing. Shared files need agreement first.
11. **Every decision gets a one-line row in `docs/11-decisions.md`** plus its reasoning in the document that owns the topic — both, in the same change, or neither.
12. **Never assume an order status.** The set is not defined (Q-023).
13. **Every change is recorded in the documentation, in the same pull request.** The plan, the doc that owns the topic, the decision log, the glossary or the open questions — whichever the change touches. A pull request with no documentation change says why. See *Documentation with every change* in `docs/09-coding-guidelines.md` (D-092).

## Where to look

| Task type | Read |
| :--- | :--- |
| **Any task** | `docs/12-glossary.md` and `docs/09-coding-guidelines.md` |
| Understanding the project | `docs/01-overview.md`, then `docs/README.md` |
| What the system must do, and in what order | `docs/02-scope-and-phases.md` |
| Something is unclear or contradictory | `docs/13-open-questions.md` |
| How the system is put together | `docs/03-architecture.md` |
| Where a file goes, or what to name it | `docs/04-tech-stack-and-structure.md` |
| Schema, migrations, concurrency, invoice numbers | `docs/05-database.md` |
| Endpoints, validation, errors, webhooks | `docs/06-api.md` |
| Writing a component, a form, or anything bilingual | `docs/07-frontend-components.md` |
| Security, tests, or the pre-merge checklist | `docs/08-security-testing.md` |
| Code style, branches, PRs, plans | `docs/09-coding-guidelines.md` |
| Anything about running it in production | `docs/10-deployment.md` |
| What has been decided, and why | `docs/11-decisions.md`, then `docs/adr/` |
| Progress, and what was promised by when | `docs/reference/mou-th.pdf` first (D-288), then `docs/02-scope-and-phases.md#schedule-and-budget` and `docs/15-acceptance-criteria.md` |
| An external system (payment, Shopee, BigSeller, mail relay) | `docs/14-integrations.md` |
| What must pass before a phase is done, and who signs off | `docs/15-acceptance-criteria.md` |
| What is being worked on now | `docs/plans/` and `docs/status/` |
| Which agent to use for a task | `docs/09-coding-guidelines.md#agent-team`, agents in `.claude/agents/` |

## Working notes

- Write documentation in English. Thai terms belong in the glossary alongside their English names.
- Reference requirements as `REQ-0NN`, questions as `Q-0NN`, decisions as `D-0NN`, source sections as `§n`.
- Do not create empty or placeholder files. A file with no real content reads as "this topic is settled and empty". If it cannot be filled accurately today, list it under *What is deliberately not written* in `docs/README.md` with what blocks it.
- Plans live flat in `docs/plans/`, numbered `001`, `002`, … There is no active or completed directory: a plan's state is the checklist inside it. **Never tick a manual test box for a check nobody performed.**
- Every change reaches `main` through a pull request.
- **Agent team.** `.claude/agents/` defines four subagents — `planner`, `developer`, `tester-security-reviewer`, `devops` (D-093). Each is bound by these rules, including rule 13.
