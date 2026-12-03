# Open Questions

Every unknown, contradiction, gap, and missing reference found in
`reference/client-summary-th.md`, plus the answers received back from the
client through the project owner on 2026-09-13.

**The source is still a client sign-off summary, not a signed contract.** A
question below is marked **RESOLVED** only where the 2026-09-13 answer settles
it outright. Where the answer explicitly says "wait", "check later", "see
example", "inspect the real data first" or "research", the question stays
**UNRESOLVED** and the entry records exactly what it is now waiting on — per
`CLAUDE.md` Rule 6, ambiguity is recorded, not guessed at, and a "we'll look at
it later" is not an answer to build on.

Every resolution creates a decision row in `11-decisions.md` (Rule 11) and,
where it changes a requirement, a matching edit in `02-scope-and-phases.md`.

Sorted by the phase they block. Phase numbers refer to `02-scope-and-phases.md`.

## Status at a glance

| Status | Count | Meaning |
| :--- | :--- | :--- |
| **RESOLVED** | 44 | Answered from 2026-09-13 on. Decision recorded in `11-decisions.md`. |
| **PARTIALLY RESOLVED** | 7 | Direction decided; one concrete detail still waits on data or an example. |
| **UNRESOLVED** | 19 | Explicitly deferred by the client ("wait", "inspect first", "research") or still genuinely open. |

---

## Blocking Phase 1 — planning and sign-off

### Q-001: The source document has not been signed off
- **Status:** RESOLVED — 2026-09-13
- **Question:** Every checkbox in `reference/client-summary-th.md` is unticked (☐). Has the client reviewed and confirmed the scope, and if so which items are agreed and which are amended?
- **Answer:** "I have reviewed the requirements and ticked all requirement items. Treat the requirements as confirmed unless another answer below explicitly changes or limits them."
- **Effect:** Every `REQ-0NN` in `02-scope-and-phases.md` that is not separately touched by Q-002 through Q-055 is now **CONFIRMED**, not PROPOSED. Requirements changed, removed or added by a specific answer below are marked individually. The source document itself is still never edited (Rule 8) — this file and `02-scope-and-phases.md` are where the confirmation is recorded.
- **Recorded in:** `11-decisions.md` D-090.

### Q-002: Meaning of the `+` symbol in section 10
- **Status:** RESOLVED — 2026-09-13
- **Question:** Four rows in §10 are marked `+` rather than `✗`: loyalty points/gift cards, K-Payment instalments, customer product reviews, and wishlist. What does `+` mean?
- **Answer:** "`+` means add to scope."
- **Effect:** All four items are **in scope**: loyalty points/gift cards, K-Payment instalments (also see Q-003), customer-written product reviews (also see Q-048), and a wishlist shown in order history. Given the 100,000 THB total budget (Q-006), loyalty points/gift cards and the wishlist are placed in a **post-launch backlog** rather than a numbered phase — see `02-scope-and-phases.md#backlog-items-confirmed-in-scope-but-not-scheduled`. This is a scheduling call, not a scope reduction; if the client wants either in an early phase, that is new direction and needs saying explicitly.
- **Recorded in:** `11-decisions.md` D-089.

### Q-003: K-Payment instalments appear both in scope and in the exclusions section
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is instalment payment in scope, given the source both describes it in §3 and excludes it with a `+` in §10?
- **Answer:** "K-Payment installments are in scope. The K-Payment key has already been provided."
- **Effect:** REQ-019 moves from "scope undetermined" into the payment feature set (REQ-016) as a confirmed capability of the K-Payment integration. A K-Payment merchant/test credential already exists — see Q-033.
- **Recorded in:** `11-decisions.md` D-089.

### Q-004: Phases 2 through 9 have no dates
- **Status:** RESOLVED — 2026-09-13
- **Question:** What are the target dates for phases 2–9?
- **Answer:** "Please create a realistic implementation schedule for me, taking into account the total budget and dependencies between phases."
- **Effect:** A proposed schedule, 2026-09-16 through 2027-03-09, is recorded in `02-scope-and-phases.md#schedule-and-budget`, built from the actual phase dependencies and the 100,000 THB budget (Q-006). **This is a proposal from the project side, not a client-set deadline** — it should go back to the client for confirmation the same way the rest of this file does, and it will move as the still-unresolved research items (BigSeller data, Shopee account) land.
- **Recorded in:** `11-decisions.md` D-090.

### Q-005: The phase 1 date is ambiguous and has passed
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is the stated `02/09` phase 1 date 2 September 2026, and is it now extended?
- **Answer:** "The old Phase 1 date can be updated. Use a realistic/current schedule rather than preserving the old 02/09 date."
- **Effect:** Phase 1 is recorded as running 2026-09-01 through 2026-09-15 in the new schedule — the old `02/09` figure is dropped entirely rather than reinterpreted.
- **Recorded in:** `11-decisions.md` D-090.

### Q-006: No cost information anywhere
- **Status:** RESOLVED — 2026-09-13
- **Question:** What is the budget or price per phase?
- **Answer:** "The total project budget is 100,000 THB overall, so manage the implementation plan carefully and keep the scope and architecture cost-conscious through go-live."
- **Effect:** 100,000 THB is the **total** figure for phases 2 through 9 (phase 1 is documentation already substantially done). This is an unusually tight budget for the integration list in this project (K-Payment, BigSeller, Shopee, Cloudflare, email). It is why several answers below are deliberately kept simple (no carrier API, no audit log, no refund engine, daily-file sync instead of a paid real-time API) and why loyalty/gift cards and the wishlist are backlog rather than scheduled. **This budget constraint should be raised back to the client explicitly** if any unresolved item below (particularly Q-013, Q-042, Q-044) turns out to demand more work than assumed here.
- **Recorded in:** `11-decisions.md` D-090.

### Q-007: The referenced contract has not been provided
- **Status:** UNRESOLVED — waiting on BigSeller data inspection
- **Question:** Section 4 defines Parent SKU / ModelSKU "as specified in the contract"; section 8 refers to permission levels "as agreed." Neither document exists. Can they be supplied?
- **Answer:** "There is no separate contract document available at the moment. We will inspect the actual data in BigSeller later to determine how Parent SKU / ModelSKU are generated and structured. Do not invent the format yet."
- **Effect:** The permission-levels half of this question is resolved separately — see Q-015 and Q-016, which give the role model directly rather than through the missing contract. The SKU half remains genuinely open and is now tracked together with Q-014 and Q-044 as one dependency: **inspecting real BigSeller product/SKU data.** No format may be assumed before that inspection happens.
- **Ask:** client / BigSeller data inspection

### Q-008: Technology stack is undecided
- **Status:** RESOLVED — 2026-09-13
- **Question:** What technology stack will be used?
- **Answer:** "Recommend the technology stack based on the confirmed requirements and project constraints. I want a practical, maintainable, cost-conscious stack suitable for this project rather than adopting Medusa JS automatically. Please document the recommendation and rationale before implementation."
- **Effect:** This was already done. [ADR-0001](adr/ADR-0001-backend-approach.md) — Next.js, TypeScript, PostgreSQL, Prisma, commerce written in-house — was Accepted on 2026-09-09, evaluated Medusa JS on exactly this project's requirements and did not choose it, and gives its full reasoning. No new stack work is needed; this answer confirms the ADR was the right call rather than requesting a different one. Nothing about the requirement changes now confirmed in this document (roles, VAT, payment, shipping tiers) requires revisiting ADR-0001.
- **Recorded in:** [ADR-0001](adr/ADR-0001-backend-approach.md), already Accepted.

### Q-009: Project email address is inconsistent in the source
- **Status:** UNRESOLVED — deprioritized, no longer blocking
- **Question:** The source asks for one mailbox, written both as `tech@tinzshop.com` and `tech@tinzshopl.com`. Which is correct, who owns it, and is it the transactional sender address too?
- **Answer:** "Skip this for now. It is not a major blocker and can be fixed later."
- **Effect:** Removed from every phase's blocking list. It still needs an answer before team tooling is registered and before the transactional sender address (Q-032) is finalized, but nothing currently waits on it.
- **Ask:** client, no target date set

---

## Blocking Phase 2 — products, variants, stock, Excel

### Q-010: VAT contradiction between sections 6 and 12
- **Status:** RESOLVED — 2026-09-13
- **Question:** Do displayed prices already include VAT, or is VAT added on top?
- **Answer:** "All product prices already include 7% VAT. Do not add VAT on top of the displayed product price."
- **Effect:** REQ-023 is rewritten: the domain totals function extracts the VAT component already embedded in the displayed price rather than adding 7% to it. Invariant 3 in `03-architecture.md` now has a settled input.
- **Recorded in:** `11-decisions.md` D-060.

### Q-011: Real stock quantities per SKU
- **Status:** UNRESOLVED — waiting on BigSeller data inspection
- **Question:** When will real on-hand stock quantities be provided, and in what format?
- **Answer:** "We need to inspect the actual stock data in BigSeller first. Do not invent the stock import format yet."
- **Effect:** No change from before, except the path to an answer is now specific: this is resolved by inspecting BigSeller directly, not by a client-supplied file. Tracked together with Q-012, Q-014 and Q-044.
- **Ask:** BigSeller data inspection

### Q-012: Current Excel file format
- **Status:** UNRESOLVED — waiting on BigSeller data inspection
- **Question:** Can a real sample of the shop's current Excel file be provided?
- **Answer:** "We need to inspect BigSeller's actual export/data format first before finalizing the Excel structure."
- **Effect:** Same dependency as Q-011. The Excel import/export format (REQ-038) is not designed against BigSeller's export shape until that export has actually been looked at.
- **Ask:** BigSeller data inspection

### Q-013: Maximum number of option types per product
- **Status:** PARTIALLY RESOLVED — the requested research is done (2026-09-13); the project's own cap is still a client decision
- **Question:** Is two option types per product (e.g. colour + capacity) enough, or are more needed?
- **Answer:** "Check the real product/variant structures used by Shopee and Lazada before deciding the maximum number of option types. Do not arbitrarily limit it to two options."
- **Effect:** One thing was already settled: **no hard-coded cap of two.** `05-database.md`'s option model is a join table (`option_type` / `option_value` / `variant_option_value`) precisely because the number was unknown, so this answer requires no schema change — it rules out ever adding a two-option assumption to validation or the UI. The requested research has now been carried out and is recorded below. It establishes that **both marketplaces cap at two, and that this is a constraint of theirs rather than a requirement of ours** — which is what "do not arbitrarily limit it to two" anticipated. It does **not** establish the number this project should enforce. That remains the residual ask, and plan 002 stays blocked on it.

#### Research: Shopee and Lazada option structures — 2026-09-13

**Shopee — a hard cap of two option types.** The Open Platform Developer Guide (*Variant management*, updated 2024-05-28) states: "Shopee supports defining variant structures with up to two levels of specifications. The total number of variants cannot exceed 50." `v2.product.init_tier_variation` repeats it: "Defining only color creates one tier, while color + size creates two tiers (maximum supported)." The Seller Education hubs for SG, MY and PH all say "Each product can have up to 2 types of variations." Shopee calls an axis a *tier variation* and a concrete combination a *model*, carrying a seller-assigned `model_sku`.

**Shopee's own combination limits contradict each other across its documentation, and no Thailand-specific figure was found:**

| Source | Stated limit |
| :--- | :--- |
| Open Platform Developer Guide | total variants ≤ 50 |
| `v2.product.init_tier_variation` error codes | options per tier ≤ 20; model count < 20 (50 for TW); 2-level combinations < 50 |
| MY and SG Seller Education | single tier ≤ 100 options; combinations ≤ 100 |

Per Rule 6 this contradiction is recorded, not resolved. Any number this project adopts should not be justified by citing one of these rows as though it were authoritative for Thailand.

**Lazada — no tier model at all; the axes are category-defined.** A Lazada product is a flat `Skus` array, and each SKU carries `SellerSku` plus whichever category attributes are marked `isSaleProp`, retrieved per category through `GetCategoryAttributes`. Lazada's Create/Update Product Q&A states: "The number of variant attributes that can be used is different for each category." There is therefore no single platform-wide Lazada cap to copy. A third-party integrator's help documentation — a secondary source, not Lazada's own — reports Lazada rejecting listings since July 2025 with `The Variations Size Exceeds Maximum Size Limit, The Size Limit is: 2`, and reports categories exposing only one flexible `Variation` attribute. **This figure should be confirmed directly in Lazada Seller Centre before it is relied on.**

**What the shop's own live listings do with the two-tier cap.** Tinzshop's real merchandising already needs three axes — edition/colour × distributor (which determines the warranty) × bundle set — and each channel works around the cap differently:

- A Shopee console listing flattens seven distinct products onto a single axis: "1. [Synnex] OLED White … 4. [Synnex] กล่องแดง Gen2 Neon … 7. [Synnex] Animal เขียว Turquoise NoGame".
- A Lazada console listing folds the distributor into the colour label — "สีขาว White (Maxsoft)" and "สีขาว White (Synnex)" as separate colours — then multiplies that by bundle "ชุด A B C".
- The shop's existing website makes every combination a separate product: "ชุดโปรโมชั่น NS2 Set # 013", "# 014", … "# 048", and "PS5 Set # 003", "# 012", "# 020".

This is the substantive finding for the cap decision: **a cap of two would reproduce on the new site the workaround the shop already runs on three channels**, rather than removing it.

**Contribution to Q-014 (SKU format):** none, beyond confirming vocabulary. Shopee's per-combination field is literally `model_sku` and its examples are free-form (`sku-black`, `sku-red-L`); Lazada's `SellerSku` is documented as "usually freely assigned". Neither platform imposes a format, so Q-014's answer lies entirely in BigSeller's data and that question is untouched by this research. Note also that a SKU is never rendered on a Shopee buyer-facing page — inspecting the public storefront cannot answer Q-014, only Seller Centre or BigSeller can.

**Sources consulted:** Shopee Open Platform Developer Guide 219 (*Variant management*); Shopee Open Platform `v2.product.init_tier_variation`; Shopee Seller Education SG article 14234, MY article 695, PH article 2990; Lazada Open Platform *Create/Update Product Q&A*; Lazada Seller Center `CreateProduct` and *Guide for Creating Products*; the shop's own public Shopee and Lazada listings, and `tinzshop.com/shop`.

- **Ask (residual):** client — two numbers. (1) The maximum number of option types per product the admin UI and the Excel import should enforce; the research rules out inheriting the marketplaces' two but does not choose the replacement. (2) The maximum number of variant combinations per product. The trade-off to put to the client either way: a product on the new site using more option types than a channel permits cannot round-trip to that channel without being flattened — which is the position the shop is in today.

- **Update — 2026-10-26:** the site mirrors Shopee's two option tiers, because Shopee is the master for options (D-094, [spec §2](superpowers/specs/2026-10-26-shopee-catalogue-mirror-database-design.md#2-owner-decisions-this-design-rests-on)). The cap the website enforces is therefore Shopee's, not a separate project decision; the client-side numbers above stay recorded as history.

### Q-014: Parent SKU and ModelSKU format rules are unknown
- **Status:** UNRESOLVED — waiting on BigSeller data inspection
- **Question:** What is the format, length, and character set of a Parent SKU and a ModelSKU, and does a ModelSKU embed its Parent SKU?
- **Answer:** "Inspect the actual BigSeller data first. We need to see examples and understand how the SKU values are generated before finalizing the rules."
- **Effect:** Unchanged in substance, but now definitively resolved by data inspection rather than by a contract that does not exist (see Q-007). Tracked together with Q-007, Q-011, Q-012 and Q-044 as one BigSeller-inspection dependency that blocks the catalogue model.
- **Ask:** BigSeller data inspection

### Q-015: "4 permission levels" but six roles are listed
- **Status:** RESOLVED — 2026-09-13
- **Question:** Are the 4 levels the staff roles only, with customer and guest being something else?
- **Answer:** "Use 6 roles: Blogger, Sale-manager, Admin, Top-level Admin, Customer, Guest / Non-logged-in Visitor. Treat Customer and Guest as actual roles in the authorization model."
- **Effect:** REQ-034 is rewritten from "4 permission levels" to six roles, and Customer and Guest move from being merely "who uses the site" into rows in the `role` table alongside the four staff roles — they now go through the same permission mechanism (`role_permission`) rather than being handled as a special case. `05-database.md` and `12-glossary.md` are updated to match.
- **Recorded in:** `11-decisions.md` D-062.

### Q-016: Which permissions are owner-configurable
- **Status:** RESOLVED — 2026-09-13
- **Question:** Can the shop owner create new roles, or only edit the existing ones?
- **Answer:** "The system should support editing permissions for the existing roles only. Do not provide functionality to create new roles."
- **Effect:** REQ-035 is narrowed: the admin UI lets the owner toggle which permissions each of the six fixed roles holds, and does not offer a "create role" screen. `role.is_system` (already in `05-database.md`) is exactly this constraint — all six rows are system rows, none deletable, none the model for a user-created row.
- **Recorded in:** `11-decisions.md` D-063.

### Q-017: Staff two-factor — email or phone?
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is the OTP by email, by phone, either, or both?
- **Answer:** "Use Email OTP. No phone/SMS OTP is required."
- **Effect:** REQ-032 is settled: email OTP only. No SMS provider is needed, which removes an entire integration from `14-integrations.md`.
- **Recorded in:** `11-decisions.md` D-064.
- **Superseded 2026-11-14:** the client later asked for no second factor at sign-in; D-232 supersedes D-064 and changes REQ-032. This record stays as history.

### Q-018: Who produces the Thai and English content
- **Status:** RESOLVED — 2026-09-13
- **Question:** Must every product, page and article exist in both languages, and who translates?
- **Answer:** "The entire website should support Thai and English. Design the content model so the relevant website content can have both language versions."
- **Effect:** Confirms REQ-007 as already designed: `05-database.md`'s per-locale row for product text, content pages and news is the right shape. **Still open, and not answered by this response:** who actually writes the translations, and what happens when one is missing. Recorded as a residual item below rather than a separate Q, since it is a detail of an otherwise-resolved requirement, not a blocker to building the bilingual mechanism itself.
- **Recorded in:** `11-decisions.md` D-031 (already Accepted; unchanged).
- **Residual:** translation ownership and fallback behaviour when a translation is missing — ask the client when convenient, does not block phase 2.

### Q-019: "Low stock" threshold is not defined
- **Status:** RESOLVED — 2026-09-13
- **Question:** At what quantity does a product become "low stock"?
- **Answer:** "We do not need a Low Stock feature. Remove this requirement rather than implementing a threshold."
- **Effect:** REQ-006 is narrowed to two public states — in stock / out of stock — removing "low stock" entirely. REQ-039's "list of products nearly out of stock" is removed from the dashboard. `12-glossary.md`'s `low_stock` and `stock_status` entries are updated.
- **Recorded in:** `11-decisions.md` D-065.

### Q-020: Audit log scope and retention
- **Status:** RESOLVED — 2026-09-13
- **Question:** How long must price/stock/order-status change records be kept, and who may read them?
- **Answer:** "We do not need Audit Logs for price, stock, or order-status changes. Remove this requirement unless another confirmed requirement explicitly requires it."
- **Effect:** REQ-040 is removed. `audit_log` is dropped from `05-database.md`'s entity map, D-016 is retired, and D-044's four invariants list drops permission-enforcement's audit dependency (the permission check itself is unaffected — only the change-history record is removed). No confirmed requirement elsewhere requires an audit trail, so nothing reinstates it.
- **Recorded in:** `11-decisions.md` D-066.

### Q-021: Product weight and dimension data
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is weight data available for the existing catalogue, and are dimensions needed too?
- **Answer:** "Shipping-related weight/dimension handling will be managed by the shipping/BigSeller side. Do not make a complex product shipping-dimension system a core requirement unless later evidence shows it is necessary."
- **Effect:** REQ-028 is simplified: shipping cost is not computed from a captured weight/dimension field on the product. Instead it follows the configurable size-tier model in Q-040 (small / medium / large), set per product by staff as a category rather than a precise measurement. `variant.weight_grams` in `05-database.md` becomes optional, informational, and not load-bearing for any calculation.
- **Recorded in:** `11-decisions.md` D-067.

---

## Blocking Phase 3 — storefront, ordering, payment, tax invoice

### Q-022: Guest checkout contradicts guest browsing restriction
- **Status:** RESOLVED — 2026-09-13
- **Question:** Can a non-registered customer complete an order, or can a signed-out visitor only see front-page products?
- **Answer:** "Non-logged-in users can only view products on the front page. Do not implement unrestricted guest browsing/guest checkout. Resolve the previous contradiction in favor of this rule."
- **Effect:** REQ-010 ("order without registering") is **removed**. REQ-053 (signed-out visitor sees only front-page products) is confirmed as the rule and is no longer contradictory. `order.customer_id` in `05-database.md` is no longer nullable for this reason — every order belongs to a registered customer. The full category/search browsing experience (REQ-001, REQ-002) is for signed-in customers; what exactly a guest's "front page" shows (whether it includes search or category browsing) is a UI detail, not a new open question.
- **Recorded in:** `11-decisions.md` D-061.

### Q-023: Order status values are never enumerated
- **Status:** UNRESOLVED — candidate proposed, still needs client review
- **Question:** What is the complete set of order statuses, and what are the legal transitions between them?
- **Answer:** "This still needs to be reviewed. Do not invent the final order-status state machine yet. Keep it as an explicit pending business decision and propose the candidate statuses/transitions for review."
- **Effect:** Still genuinely open — `D-018` in `11-decisions.md` still holds: no code may assume a status set. A **candidate** is proposed below for the client to react to; it is not adopted.

  **Candidate statuses**, reflecting the two stock-deduction flows now confirmed in Q-024:

  | Status | Applies to | Meaning |
  | :--- | :--- | :--- |
  | `pending_payment` | Normal order, pre-order deposit | Order placed, K-Payment not yet confirmed |
  | `paid` | Normal order | Payment confirmed, stock deducted |
  | `awaiting_supplier` | Dropship | Staff checking supplier availability before payment is allowed (Q-047) |
  | `awaiting_stock` | Pre-order | Deposit or full payment received; goods not yet arrived (Q-024) |
  | `received` | Pre-order | Goods arrived from supplier; final stock deduction and balance due (Q-024) |
  | `shipped` | All | Handed to carrier via BigSeller |
  | `cancelled` | All | Order will not be fulfilled |
  | `completed` | All | Delivered, no further action expected |

  **Not proposed:** a `refunded` status, since refund payout is out of scope (Q-036); the abbreviated tax invoice/full tax invoice split does not need its own status, since it happens on top of `paid`.

- **Ask:** client — send this candidate back for review before it is built.

### Q-024: When is stock deducted?
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is stock committed at order placement or at payment confirmation, and how is an unpaid order's hold released?
- **Answer:** For normal orders: "Deduct stock only after payment is completed. Export the resulting stock/order data to Excel. Use the Excel export to update BigSeller daily." For pre-order: "There can be a quota for delayed-delivery products where the customer pays the full amount before the product is physically received. The actual sale/stock deduction should happen when the product arrives and is recorded as received, not before."
- **Effect:** Two distinct flows, and they must not be merged into one:

  1. **Normal order:** no stock reservation at order placement. `03-architecture.md`'s order flow moves the `SELECT … FOR UPDATE` / deduct step from "order placed" to "K-Payment webhook confirms payment" (see also Q-030 — since bank transfer is removed, this is always the K-Payment webhook now). A daily Excel export of stock/order changes feeds BigSeller (see Q-043).
  2. **Pre-order:** a reservation **quota**, not a stock deduction, is held against the release-date cap when the order (full payment or deposit, per Q-041) is placed. The actual `variant.stock_quantity` deduction happens only when staff record the goods as **received** from the supplier — a new staff action, not an automatic one.

  `05-database.md`'s "what cannot be modelled yet" table drops this row; the reservation-quota concept for pre-order is new modelling work for phase 5, not phase 3.
- **Recorded in:** `11-decisions.md` D-068.

### Q-025: Registered tax identification number
- **Status:** UNRESOLVED — not yet available
- **Question:** When will the shop's registered tax ID be available?
- **Answer:** "Not available yet. Keep this pending."
- **Effect:** No change. Still blocks legally correct invoice issuance and go-live (`10-deployment.md`'s go-live checklist).
- **Ask:** client, no target date set

### Q-026: Abbreviated tax invoice or full tax invoice?
- **Status:** RESOLVED — 2026-09-13
- **Question:** Do any customers need a full tax invoice with name, address and tax ID?
- **Answer:** "The website only needs to issue a simplified tax invoice."
- **Effect:** REQ-024 is confirmed as written — the abbreviated (simplified) tax invoice is the only document the website itself generates. See Q-027 for what happens when a customer needs more than that.
- **Recorded in:** `11-decisions.md` D-069.

### Q-027 (extended): Full tax invoice handling and invoice numbering
- **Status:** RESOLVED (process) / PARTIALLY RESOLVED (exact output format)
- **Question:** Where does a full tax invoice come from, and what fields does the site need to collect for it? What is the invoice number format, and does the sequence reset annually?
- **Answer:** "The real/full tax invoice is handled by another system/website. Our website should: generate only the simplified invoice itself; send/provide the necessary invoice data to the other system; if a customer requests the full invoice, provide the necessary customer information such as name, address, personal tax ID / national ID where applicable, company legal entity tax ID (10 digits). The full tax invoice is ultimately generated by the other website/system. Most customers will use the simplified invoice. Please also request/inspect an example invoice before finalizing the exact output format."
- **Effect:** REQ-026 is unaffected (5-year retention still applies to whatever we hold). A new customer-data requirement follows from this: the customer record must be able to optionally hold a personal tax ID / national ID and a 10-digit company tax ID, and an order must be able to export enough data (customer identity + order total + line items) for the other system to build a full tax invoice from. This is added to `05-database.md`'s customer and order model as new, confirmed structure. **What is still open:** the exact simplified-invoice output format and the exact export shape for the other system, both of which explicitly wait on an example document that has not yet been supplied. Invoice number format (prefix, year reset, width) is unaffected by this answer and remains open under the original Q-027 wording.
- **Recorded in:** `11-decisions.md` D-069.
- **Ask (residual):** an example invoice, and the invoice number format — client

### Q-028: PDPA deletion versus 5-year document retention
- **Status:** RESOLVED — 2026-09-13
- **Question:** How is a PDPA deletion request handled for a customer with past orders subject to 5-year retention?
- **Answer:** "Tax/accounting-related documents are allowed to retain the necessary customer information for legal/accounting purposes. Treat this as an accepted retention exception rather than deleting legally required tax/accounting data."
- **Effect:** D-017 in `11-decisions.md` moves from Blocked to Accepted: a PDPA deletion request erases personal fields on the customer record and on order data **not** covered by the retention rule, and leaves the financial/tax-relevant fields on retained documents untouched, disclosed to the customer as a stated exception at the point they request deletion.
- **Recorded in:** `11-decisions.md` D-070 (supersedes the Blocked status of D-017).

### Q-029: Is PromptPay in the first phase?
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is standalone PromptPay in scope, or only PromptPay via K-Payment?
- **Answer:** "Do not implement standalone PromptPay. Payment should be handled through K-Payment only."
- **Effect:** REQ-017 (standalone PromptPay) is **removed**. PromptPay exists only as the QR option inside the K-Payment flow, which was already how `14-integrations.md` described the K-Payment discussion notes — this closes the ambiguity in the requirement's favour.
- **Recorded in:** `11-decisions.md` D-071.

### Q-030: Bank transfer slip verification workflow
- **Status:** RESOLVED — 2026-09-13
- **Question:** What must staff check on a bank-transfer slip, and what happens on a mismatch or a missing slip?
- **Answer:** "Bank-transfer slip verification is no longer required because the payment flow will use K-Payment only. Remove the bank-transfer slip workflow from the implementation scope."
- **Effect:** This is a large change, not a small one. REQ-015 (bank transfer with slip upload) is **removed** entirely. **K-Payment becomes the sole payment method for every order from phase 3 onward**, not introduced later in phase 4 as previously sequenced. Since K-Payment credentials already exist (Q-033), the schedule in Q-004 folds K-Payment integration into phase 3 rather than phase 4 — see `02-scope-and-phases.md#schedule-and-budget`. `payment_slip` is dropped from `12-glossary.md`'s payment terms and from the file-upload rules in `08-security-testing.md`.
- **Recorded in:** `11-decisions.md` D-072.

### Q-031: Which notification emails can customers switch off
- **Status:** RESOLVED — 2026-09-13
- **Question:** Can a customer disable transactional email such as payment confirmation?
- **Answer:** "The requirement is not about allowing customers to disable transactional emails. Instead, customers should be able to view/filter order-status history and choose which period/status range they want to see. Please interpret the existing requirement accordingly and avoid implementing a notification opt-out system unless another confirmed requirement requires it."
- **Effect:** REQ-042 is rewritten from "customers control their own notifications" to "a customer can view and filter their order-status history by date range and by status" — a read/filter feature on the customer's order-history page, not a settings toggle. Transactional email (REQ-041) is sent unconditionally at every step; there is no opt-out anywhere in scope.
- **Recorded in:** `11-decisions.md` D-073.

### Q-032: Transactional email sending domain and provider
- **Status:** PARTIALLY RESOLVED — direction set, provider/domain detail pending
- **Question:** Who sends transactional email, and who controls DNS for sender authentication?
- **Answer:** "Use mail-relay as the current direction for transactional email. Keep exact provider/domain configuration as an implementation/configuration detail to finalize later."
- **Effect:** The category of solution is decided — a mail-relay service, configured through the adapter interface in `04-tech-stack-and-structure.md` so no specific vendor is named in domain code. The specific provider, sending domain, and DNS records are still open and depend on Q-053 (who controls tinzshop.com's DNS).
- **Recorded in:** `11-decisions.md` D-074.
- **Ask (residual):** specific mail-relay provider and DNS access — client, before phase 3 email actually needs to send

---

## Blocking Phase 4 — carrier, refunds, claims, shipping rules

*(K-Payment card payment itself is now scheduled in phase 3 — see Q-030 — so this phase is lighter than originally planned.)*

### Q-033: K-Payment merchant account and test data
- **Status:** PARTIALLY RESOLVED — credentials available, testing pending
- **Question:** When will the K-Payment merchant account and test credentials be available?
- **Answer:** "K-Payment merchant/test credentials are already available. The remaining task is to proceed with testing."
- **Effect:** No longer a blocker to starting the integration. `14-integrations.md`'s K-Payment status moves from NOT RESEARCHED toward RESEARCHED once the test credentials are actually exercised against the sandbox; that testing has not happened yet and is the next concrete step, not this documentation update.
- **Ask (residual):** conduct sandbox testing — developers, phase 3

### Q-034: First shipping carrier not selected
- **Status:** RESOLVED — 2026-09-13
- **Question:** Which carrier — Flash, Kerry or Thailand Post — should be integrated first?
- **Answer:** "Do not build direct carrier integrations for now. Shipping is handled through BigSeller."
- **Effect:** REQ-029 (integrate at least one real carrier) is **removed**. No carrier adapter is built. `14-integrations.md`'s "Shipping carrier" section is retired as a system we integrate with — BigSeller already covers this per Q-043.
- **Recorded in:** `11-decisions.md` D-075.

### Q-035: Return and warranty period, and who pays return shipping
- **Status:** RESOLVED — 2026-09-13
- **Question:** What is the return/warranty window, and who pays return shipping?
- **Answer:** "Return/warranty handling is case by case. Each marketplace/platform provides some level of support, and cases are handled directly between the customer and the shop. Do not build a complex centralized return/warranty policy engine unless later requirements require it."
- **Effect:** No fixed window or cost-allocation rule exists to encode. REQ-014's scope is reduced to letting a customer submit contact details and a description of the issue for staff to handle manually — no automated eligibility check, no policy engine.
- **Recorded in:** `11-decisions.md` D-076.

### Q-036: How are refunds actually paid out?
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is a refund a manual bookkeeping record, or an automated payout through K-Payment?
- **Answer:** "Refund handling is not part of this system's responsibility. Treat it as out of scope."
- **Effect:** REQ-018 (full and partial refunds with history) is **removed**. If staff need to record that a refund happened outside the system, that is a note on the order, not a feature — and nothing currently confirmed asks even for that.
- **Recorded in:** `11-decisions.md` D-077.

### Q-037: Cancellation rules once shipping has started
- **Status:** RESOLVED — 2026-09-13
- **Question:** Are post-shipment returns handled entirely outside the system?
- **Answer:** "Handle this case by case. Do not implement a complex post-shipment cancellation/return workflow unless later confirmed."
- **Effect:** REQ-013 (request cancellation of an unshipped order) stands for the pre-shipment case. Nothing is built for post-shipment cancellation; it is a staff-handled conversation, consistent with Q-035.
- **Recorded in:** `11-decisions.md` D-076.

### Q-038: Warranty claim workflow
- **Status:** RESOLVED — 2026-09-13
- **Question:** What information is collected for a warranty claim, and who handles it?
- **Answer:** "Warranty depends on the individual product. There are distributors in Thailand. Warranty claims should be sent to the relevant distributor/representative. This does not need to be handled inside our system."
- **Effect:** REQ-014 does not need an in-system claim state machine. The site's role is limited to displaying the correct distributor/contact information per product (data on the product or its Sale Page — see Q-049) so the customer can pursue the claim themselves.
- **Recorded in:** `11-decisions.md` D-078.

### Q-039: Shipping label format
- **Status:** PARTIALLY RESOLVED — direction set, exact format pending an example
- **Question:** Does the label need to be the carrier's own barcoded label, or is a self-printed address label acceptable?
- **Answer:** "All order shipping operations are handled through BigSeller. However, our website should ideally support printing a simple shipping/address label from the order data. Please inspect an example label before finalizing the exact format. Tracking number is not required as a core feature at this stage. It can be exported/imported into BigSeller if needed."
- **Effect:** REQ-031 (tracking number visible to customer) is downgraded from a core requirement to an optional BigSeller export/import detail. A new light requirement is confirmed: print a simple address label (name, address, phone) from order data — no carrier barcode, no carrier API. The exact layout waits on an example label.
- **Recorded in:** `11-decisions.md` D-075.
- **Ask (residual):** an example label — client

### Q-040: Shipping rule parameters
- **Status:** RESOLVED (tiers and configurability) / open (measurement basis)
- **Question:** What shipping rules are needed on day one?
- **Answer:** "Current shipping concept: Small products (e.g. Nintendo/PS5 discs) — 50 THB. Medium products (e.g. controllers) — 100 THB. Large products — free shipping. The classification should eventually be based on weight or dimensions, but we need to review which measurement is more appropriate. Shipping prices should be configurable by the shop owner."
- **Effect:** REQ-030 is confirmed with a concrete three-tier model — small / medium / large, each a shop-owner-configurable price, defaulting to the candidate values above. Consistent with Q-021: the tier is a category staff assign, not a computed function of a captured weight or dimension figure, until the client decides which measurement basis is worth the extra data entry.
- **Recorded in:** `11-decisions.md` D-079.
- **Ask (residual):** weight vs. dimensions as the long-term classification basis — client

---

## Blocking Phase 5 — pre-order, dropship, Shopee stock sync

### Q-041: Pre-order deposit percentage and balance due date
- **Status:** RESOLVED — 2026-09-13
- **Question:** What is the deposit percentage, and when is the balance collected?
- **Answer:** "Do not hard-code the deposit percentage or balance timing. Design it so the shop owner can configure these values themselves."
- **Effect:** REQ-048 is confirmed with owner-configurable deposit percentage and balance-collection timing, stored as data (similar in spirit to the shipping tiers in Q-040 and the role permissions in Q-016) rather than a constant in code.
- **Recorded in:** `11-decisions.md` D-080.

### Q-042: Shopee Partner account and test shop
- **Status:** PARTIALLY RESOLVED — sandbox access exists; live go-live and the owner's authorization are pending
- **Question:** Is a Shopee Partner account and test shop available?
- **Answer:** "Shopee Partner/Test access is not available yet. Keep this pending." (2026-09-13)
- **Update — 2026-10-26:** sandbox access has existed since 2026-10-20 (Test Partner and sandbox shop; see `14-integrations.md`). The live app still needs go-live and the shop owner's authorization before production use.
- **Effect:** Research and build against the sandbox are unblocked. Anything needing the live host or the live partner key still waits.
- **Ask:** client, no target date set (live go-live and authorization)

### Q-043: BigSeller live API versus daily file import — undecided
- **Status:** RESOLVED — 2026-09-13
- **Question:** Which approach — paid realtime API or daily file import — is used for stock sync?
- **Answer:** "Use daily file export/import as the primary approach. The BigSeller paid API / real-time approach is a secondary/future option, potentially to be implemented later if the purchase/order volume justifies it. Do not make the paid real-time API a Phase 1 dependency."
- **Effect:** `03-architecture.md`'s "stock changing somewhere else" flow is decided: the scheduled-file-import branch, not the live-API branch. This directly enables Q-024's normal-order flow (deduct at payment, export daily to update BigSeller) and removes the paid API entirely from the phase 5 budget.
- **Recorded in:** `11-decisions.md` D-081.
- **Update — 2026-10-26:** for the catalogue direction, the daily BigSeller file is superseded by a 10-minute pull of the Shopee Open API (D-095). Stock now reaches Shopee from BigSeller, and our site reads it from Shopee.

### Q-044: BigSeller account, codes and pricing
- **Status:** PARTIALLY RESOLVED — account exists, SKU data still pending
- **Question:** Does the shop have a BigSeller account, what does the API cost, and how do BigSeller codes map to Parent SKU / ModelSKU?
- **Answer:** "The shop already has a BigSeller account. However: BigSeller has limitations regarding access/opening APIs for smaller retailers. We need to inspect the real BigSeller data. We need example SKU data. We need to understand how SKU codes are generated. We need to determine who generates them. We need to establish how they map to Parent SKU / ModelSKU. Do not finalize the SKU rules until the actual BigSeller examples are reviewed."
- **Effect:** The account-existence half is resolved (yes, and API access for a smaller retailer may be limited — consistent with Q-043's choice of the file-based approach as primary). The SKU mapping half joins Q-007, Q-011, Q-012 and Q-014 as the same underlying dependency: **someone needs to sit down with the real BigSeller account and pull actual product/stock/SKU examples before the catalogue's identity rules can be finalized.**
- **Ask (residual):** BigSeller data inspection — this is the single most-blocking research task left in the project; it gates four separate questions.

### Q-045: How to extract data from Shopee
- **Status:** UNRESOLVED — research required
- **Question:** How is data extracted from Shopee, and what are its real-world limitations?
- **Answer:** "Wait for actual examples/data before finalizing the Shopee extraction design. Keep this as a research item for now."
- **Effect:** No change. Blocked on Q-042 (no Shopee access yet) as well as being its own research task.
- **Ask:** research, blocked on Q-042

### Q-046: Stock discrepancy detection and reconciliation
- **Status:** RESOLVED — 2026-09-13
- **Question:** What is the reconciliation process, and which system wins when Shopee and site stock disagree?
- **Answer:** "Use Shopee as the primary reference/source of truth when stock data conflicts. Document the daily synchronization/reconciliation flow around this decision."
- **Effect:** Shopee is authoritative on conflict. The daily reconciliation flow itself — exactly how a discrepancy is detected given the file-based sync in Q-043 — still depends on seeing real Shopee and BigSeller export formats (Q-045), but the authority rule needed to design it is now fixed.
- **Recorded in:** `11-decisions.md` D-082.

### Q-047: Dropship supplier confirmation before payment
- **Status:** RESOLVED — 2026-09-13
- **Question:** How does the shop confirm supplier stock before the customer pays for a dropship item?
- **Answer:** "Before the customer places/pays for a dropship order: the customer should have a Contact Staff / Check Availability action. Staff checks with the supplier. If stock is available, staff authorizes/allows the customer to proceed with the order. If stock is unavailable, staff contacts the customer and cancels the request/order. Do not assume normal immediate checkout for dropship products."
- **Effect:** REQ-050 gains a concrete pre-payment gate: a dropship product shows a "Contact staff / Check availability" action instead of an immediate add-to-cart-and-pay flow. This produces the `awaiting_supplier` candidate status in Q-023.
- **Recorded in:** `11-decisions.md` D-083.

---

## Blocking Phase 6 — news, content pages, reports

### Q-048: "Product review" means two different things
- **Status:** RESOLVED — 2026-09-13
- **Question:** Are the staff blog category and the customer-written feature the same thing, and is the customer-written one in scope?
- **Answer:** "There is no 'product review' blog/news feature. The system should have: Blog/News content written by staff. A separate product review feature where customers can review products. Keep these as separate concepts."
- **Effect:** Two distinct, both-confirmed features. REQ-047 (game news, staff-written, with categories) drops "product reviews" as a news category. A new requirement is added for customer-submitted product reviews, consistent with Q-002 confirming this was in scope all along — see `02-scope-and-phases.md`'s new REQ-054.
- **Recorded in:** `11-decisions.md` D-084.
- **Update — 2026-10-29:** the old site's news has a "Reviews" category (slug `reviews`, with children "Nintendo" and "PS5"), which plan 012 first imported as a news category (D-125, owner O-1). Asked again, the project owner answered: "เขียน blog/news ไม่มี review มีแค่ product ที่ให้ลูกค้า review" (blog/news has no review; only products have reviews, written by customers). On "Uncategorized": "just leave it, just show it when on the news page that does not query the category". **Effect:** news has no review category; the review tree is excluded from the import and an article only in it is soft-deleted, and Uncategorized is kept but has no tab or tag — recorded in `11-decisions.md` D-139, which supersedes D-125; plan 012 Task 7.
- **Update — 2026-10-29 (clarification):** the project owner clarified the answer above: "there is still รีวิวสินค้า, but the requirement means รีวิวสินค้า that a blogger creates. รีวิวสินค้าโดยลูกค้า (customer product reviews) is not about this feature; it is about the other feature (REQ-054)." **Effect:** staff-written (blogger) product reviews are news again; the old `reviews` category tree is listed and shown as "รีวิวสินค้า", and only customer reviews (REQ-054) are the separate feature. Uncategorized stays unlisted. Recorded in `11-decisions.md` D-140, which supersedes the review part of D-139 and restores D-125; plan 012 Task 8. The owner re-runs the import once with `?full=1` to restore the articles and links that D-139 removed.

### Q-049: Relationship between a product's sale page and news articles
- **Status:** RESOLVED — 2026-09-13
- **Question:** Is the "Sale page" the normal product page, a separate landing page, or linked news articles?
- **Answer:** "The Sale Page is a separate page, not simply the normal product page and not just a news article."
- **Effect:** A new content type, distinct from both the product page and a news article. Added as REQ-055 in `02-scope-and-phases.md`. It is also where the distributor/warranty contact information from Q-038 can reasonably live.
- **Recorded in:** `11-decisions.md` D-085.
- **Note:** existing/old content should be migrated into the new system before this is built out — see the phase 6 goal in `02-scope-and-phases.md`.

### Q-050: Accounting export format and fields
- **Status:** UNRESOLVED — pending review
- **Question:** What file format and columns does the accounting team need?
- **Answer:** "The exact accounting data/format still needs to be reviewed. Keep this pending and do not invent the accounting team's required columns yet."
- **Effect:** No change. REQ-027 still cannot specify its output shape.
- **Ask:** client, no target date set

---

## Blocking Phase 7 — testing, training, go live

### Q-051: Staff training scope
- **Status:** RESOLVED — 2026-09-13
- **Question:** How many staff, in which roles, in what format, is written Thai material required?
- **Answer:** "Create one complete training version/manual in Thai rather than separate versions for different roles."
- **Effect:** One combined Thai-language manual covering all six roles, rather than role-specific documents. Simpler and cheaper, consistent with the 100,000 THB budget.
- **Recorded in:** `11-decisions.md` D-086.

### Q-052: Acceptance criteria and who signs off
- **Status:** RESOLVED — 2026-09-13
- **Question:** What counts as passing each phase, and who signs off?
- **Answer:** "Please design the acceptance criteria and sign-off process for me. Create practical acceptance criteria for each phase, including what must be tested/passed before a phase can be considered complete."
- **Effect:** Drafted in a new document, `15-acceptance-criteria.md`, covering all nine phases. **This is a proposal from the project side and needs a named approver from the client**, which nobody on the build side can supply — see the residual item below.
- **Ask (residual):** who at the shop signs off each phase — client

### Q-053: Domain, DNS and production environment ownership
- **Status:** RESOLVED — 2026-09-13
- **Question:** Who owns the tinzshop.com domain, DNS, and the production hosting account?
- **Answer:** "The domain/hosting ownership is currently with my father. Keep the exact account/access details as an operational dependency rather than blocking development."
- **Effect:** Ownership is known; the specific account credentials and access process are not yet arranged, and are explicitly treated as an operational task rather than a design blocker. It still must be resolved before phase 7 go-live (TLS, DNS, email sender authentication in Q-032, Cloudflare in Q-054 all need it), but it no longer blocks the architecture or earlier-phase work.
- **Recorded in:** `11-decisions.md` — no new D-row; this is an operational fact, not a design decision.
- **Ask (residual):** actual DNS/hosting account access, arranged with the domain owner — client, before phase 7

---

## Blocking Phase 8 — security and bot verification

### Q-054: Cloudflare scope and account ownership
- **Status:** RESOLVED — 2026-09-13
- **Question:** Which Cloudflare capabilities, on what plan, owned by whom?
- **Answer:** "Use Cloudflare Free. The immediate purpose is mainly to verify/configure the necessary security/bot protection functionality. Do not introduce paid Cloudflare services unless a future requirement justifies them."
- **Effect:** Cloudflare Free plan, scoped to basic security and bot protection (WAF managed rules, bot fight mode, DNS proxying) — no paid tier. Account ownership follows Q-053 (the domain owner).
- **Recorded in:** `11-decisions.md` D-087.

---

## Blocking Phase 9 — database backup

### Q-055: Backup retention and recovery targets
- **Status:** RESOLVED — 2026-09-13
- **Question:** How long are backups kept, where stored, how much data loss is acceptable, must a restore be tested?
- **Answer:** "Keep the backup design lightweight for now. Transaction data is also recorded in BigSeller, and long-term retention of our application's transaction database is not considered a priority at this stage. Please propose a reasonable backup strategy that fits the 100,000 THB total budget without over-engineering it. Keep the final retention/recovery policy documented as a decision that can be revisited later."
- **Effect:** A lightweight strategy is proposed in `10-deployment.md#backup`: automatic daily full-database backup, 30-day rolling retention, one restore performed and timed before go-live, no point-in-time recovery. It leans on BigSeller already holding a secondary record of transaction data, which is why deep retention is not worth the budget here. Explicitly recorded as revisitable, not a permanent policy.
- **Recorded in:** `11-decisions.md` D-088.

---

## Blocking Phase 2 — Shopee catalogue mirror

### Q-056: Shopee's daily API call limit for this app
- **Status:** UNRESOLVED — not yet researched
- **Question:** What is Shopee's daily API call limit for this app, and does the full stock sweep in plan 010 stay under it at the real catalogue size?
- **Answer:** None yet.
- **Effect:** The stock sweep runs every 10 minutes and costs about catalogue ÷ 50 base-info calls plus one `get_model_list` per item with models ([spec §8](superpowers/specs/2026-10-26-shopee-catalogue-mirror-database-design.md#8-risks-and-what-to-verify-in-the-sandbox-before-building)). The category design shows roughly 700 products. Measure with `sync_run.api_calls` in the sandbox; confirm the limit before go-live.
- **Ask:** developers, then Shopee support

### Q-057: Do the Shopee sandbox ids count as account identifiers?
- **Status:** RESOLVED — 2026-10-28 (project owner)
- **Question:** The sandbox Test Partner id and sandbox shop id appear in test fixtures, the catalogue mirror spec and plan 010. Hard rule 2 forbids committing "a real account identifier". Are sandbox ids such identifiers, to be replaced by invented values, or acceptable as test data?
- **Answer:** Acceptable as test data. The project owner (2026-10-28): "its the test account that we going to use first". They are the sandbox test account the project develops against, not a live shop (D-112).
- **Effect:** The sandbox ids stay in fixtures, the spec and plan 010. Hard rule 2 still applies to live shop and partner ids. No secret is involved: the partner key and tokens never appear in the repository (`14-integrations.md#credential-required-1`). If the answer is "replace them", the fixtures, the spec's evidence line and plan 010's test values change; signature test vectors would need recomputing with the invented ids.
- **Ask:** project owner

### Q-058: How do we read a Shopee kit item's components, price and stock?
- **Status:** UNRESOLVED — not yet researched
- **Question:** How can the app read the component items and quantities of a Shopee kit item (a ชุดโปรโมชั่น set made with `v2.product.add_kit_item`)? And do `v2.product.get_item_base_info` and `v2.product.get_model_list` return a kit's price and stock the way they do for a normal item?
- **Answer:** None yet. Checked in the sandbox on 2026-10-28: `v2.product.get_kit_item` does not exist (`error_not_found`), so no Shopee API to read a kit's components is known. `v2.product.add_kit_item` failed with `product.error_busi` "Unexpected description type OR description setting." for every description form tried (request id `e3e3e7f35ee4b1f520cdd1b6c5fea800`), so no real kit exists in the sandbox to inspect.
- **Effect:** Until answered, a kit is stored and shown as a product with `channel_item.is_kit = true` and its own price and stock as the mirror reads them; its components are not stored. The ชุดโปรโมชั่น section and the product page badge depend only on the kit flag from `get_item_list` (`tag.kit`). If kit price or stock do not come through like a normal item's, the mirror's kit rows would be wrong and need another source (spec §8 risk 5).
- **Ask:** developers, then Shopee support

---

## Delivery plan and hosting (project owner, 2026-11-14)

### Q-062: Delivery plan, payment stages and scope changes for the MOU
- **Status:** RESOLVED — 2026-11-14
- **Question:** The project needs a payment agreement (MOU) with clear stages. Which work goes into which stage, by when, how is each stage accepted, and what is cut?
- **Answer:** The project owner's answers of 2026-11-14, on the client's behalf. The MOU still needs the client's signature.
  - The MOU covers all work in the 100,000 THB budget, in four payment stages of 20/30/30/20%, due 2026-12-15, 2027-01-12, 2027-02-09 and 2027-03-02 (D-193). Stage 1 is paid only when all its work is done.
  - Stage 1 includes AWS DEV and PROD with automatic deployment, and PROD shows the news section with a maintenance notice (ADR-0004, D-190 to D-192).
  - Every stage is accepted against a UAT checklist on DEV and signed by the client's owner before it is paid (D-194).
  - Cut: the return, warranty and claim contact path (REQ-014, D-195), PDPA self-service (REQ-046, D-197), loyalty points and gift cards (D-199), and a direct BigSeller connection (D-201).
  - Kept, but changed: cancellation by staff only (REQ-013, D-196); the wishlist, scheduled in stage 3 (REQ-056, D-199); the stock cut from an Excel export rather than a separate admin page (REQ-020, D-201); phase 8 renamed "Security", with phases 8 and 9 delivered in stage 4 before ordering opens (D-198).
  - Commercial terms: a stage may slip up to four weeks at no extra cost; change requests are priced per man-day; bugs against a UAT checklist are fixed free for one month after stage 4; all external running costs are the client's (D-200).
- **Effect:** Replaces the proposed phase dates (D-090) that answered Q-004. Phases in `02-scope-and-phases.md` still group the requirements; stages set the delivery order. Q-052's residual (a named approver) is closed by D-194. The MOU, with names, the payment split and tax details, was kept outside this repository until D-288 put it in `docs/reference/mou-th.pdf`.
- **Ask:** client, via the project owner — signature pending

### Q-063: Which AWS services run the application, database, jobs and backups?
- **Status:** PARTIALLY RESOLVED — file storage decided (2026-11-18, project owner); compute, database, jobs, backups and the monthly cost still open
- **Question:** ADR-0004 puts Tinzshop on AWS but names no service. What runs the Next.js application, the PostgreSQL database, the scheduled jobs (the 10-minute Shopee pull, the news import), file storage (the news images that must leave the old site before it shuts down, D-127) and the daily backup, in which region, and what does it cost each month?
- **Answer:** File storage only, from the project owner on 2026-11-18: Amazon S3 in `ap-southeast-7` (Asia Pacific (Thailand)), regional endpoint `https://s3.ap-southeast-7.amazonaws.com` (D-274); one bucket per environment, DEV reached with the IAM user `tinzshop-dev` and PROD meant to use an IAM role once hosting is chosen (D-275); images public through a bucket policy on `news/*` only (D-276). Nothing yet for the rest.
- **Effect:** Plan 017 (news image upload) may write the S3 adapter, the only provider-specific code allowed so far, once the owner approves that plan; the set-up is in `10-deployment.md#file-storage`. Copying the imported news images into the bucket (D-127) is now possible and is a later plan. The rest still blocks stage 1's DEV and PROD set-up and the CI/CD pipeline: until it is answered, no other infrastructure or provider-specific code is written. The answer must still meet `10-deployment.md`, including backup and restore (D-088), and its monthly cost, the bucket's included, belongs in the client's running-cost sheet (D-200). Backing up the images is Q-071.
- **Recorded in:** `11-decisions.md` D-274 to D-276.
- **Ask (residual):** compute, database, jobs, backups and cost — developers, then the project owner

### Q-064: Is Cloudflare still in front of the site now that hosting is AWS?
- **Status:** UNRESOLVED — not yet asked
- **Question:** D-087 chose Cloudflare Free for security and bot protection before hosting was known. Now that hosting is AWS (ADR-0004) and phase 8 is renamed "Security" (D-198), is Cloudflare still the security layer, or is stage 4's security work done another way?
- **Answer:** None yet.
- **Effect:** Decides what stage 4's security item is. D-087 stands until this is answered. Either way it needs DNS access for `tinzshop.com` (Q-053).
- **Ask:** project owner

### Q-071: Are the news images in the PROD bucket backed up, and how?
- **Status:** UNRESOLVED — raised 2026-11-18 by plan 017
- **Question:** The daily backup (D-088) covers the database. The news images staff upload live in S3 (D-274), outside the database. Should the PROD bucket keep earlier versions (S3 versioning), be copied somewhere else, or rely on nothing being deleted by the application, and for how long is a removed image kept?
- **Answer:** None yet.
- **Effect:** Plan 017 deletes no object (D-279), so the application cannot lose an image; an operator's mistake or a deleted bucket could. Whatever is chosen adds to the client's running costs (D-200) and belongs in `10-deployment.md#backup`. Not a blocker for plan 017.
- **Ask:** project owner

### Q-072: Should PROD's IAM role be allowed only to upload news images?
- **Status:** UNRESOLVED — raised 2026-11-20 by plan 017's security review
- **Question:** Should PROD's IAM role be narrowed to `s3:PutObject` on `<bucket>/news/*` only (no List, Get or Delete), since the app only uploads and there is no versioning or backup yet (Q-071)? A leaked key or a compromised server could otherwise delete every image.
- **Answer:** None yet.
- **Effect:** D-275 and the policy in `10-deployment.md#file-storage` are unchanged until it is answered: PROD is meant to get "the same policy" as the DEV user (`s3:ListBucket`, and `s3:PutObject`, `s3:GetObject`, `s3:DeleteObject` on every object). Plan 017's code only calls `PutObject` under `news/`, so a narrower PROD role would not change the application; the later orphan clean-up job (D-279) would need List and Delete back, or a role of its own. Not a blocker for plan 017; it must be answered before the PROD bucket exists (Q-063).
- **Ask:** project owner

---

## Blocking Phase 3 — customer authentication (plan 014)

### Owner request not in the source: Google sign-in
Not a question. The client source (`reference/client-summary-th.md`) does not mention Google sign-in or Amazon Cognito. Both are the project owner's request of 2026-11-03, approved 2026-11-04 (D-152, D-154, ADR-0003); the source's REQ-011 asks only for customer registration and sign-in. Treat them as the project owner's decisions, not as client requirements, until the client confirms them.

### Q-059: Who owns and pays for the AWS account at go-live?
- **Status:** UNRESOLVED — not yet asked
- **Question:** Customer login runs on Amazon Cognito (ADR-0003). Who owns the AWS account that holds the production user pool, the pre sign-up Lambda and the Amazon SES sender, and who pays for it: the client or us?
- **Answer:** None yet.
- **Effect:** It affects the handover, not the build. Until it is answered, the dev pool runs in the project owner's account. The free tier covers 10,000 monthly active users (O-1); Amazon SES emails cost a little. The production sender also needs DNS records on tinzshop.com, whose control is Q-053.
- **Ask:** client, via the project owner

### Q-060: Should a wrong code on a confirmed account reveal that the account exists?
- **Status:** RESOLVED — 2026-11-11
- **Question:** The verify step treated "this account is already confirmed" as the sign that the emailed code was a reset code, and then asked for a new password (spec §6.1, O-9). `ConfirmSignUp` reports that status before it checks the code, so a stranger who registers a victim's email and types any 6 digits (such as 000000) would be shown the choose-a-password step and learn the email has an account. Should the step stay as the spec said, or give one answer for every code?
- **Answer:** The project owner chose "same answer" (2026-11-11). The verify step answers a confirmed account exactly like a wrong code. The verify page always shows the link "Got a password-reset email instead? Set a new password", which leads to the reset-code step for the email in the pending cookie, without sending a new code.
- **Effect:** No account-existence leak at verify. The owner of an existing account takes one extra click. Recorded as D-179; spec §6.1 and `06-api.md` updated.
- **Ask:** project owner

### Q-061: Can a stranger keep an account they registered with someone else's email?
- **Status:** RESOLVED — 2026-11-11
- **Question:** A stranger registers a victim's email with the stranger's own password and never confirms it. When the victim later registers, `SignUp` says the user exists, `ForgotPassword` fails because the email is not verified, so the app resends the sign-up code. The victim enters it and so confirms the stranger's account, with the stranger's password; a later Google sign-in links to it and keeps it. The pre sign-up Lambda's protection (D-168) exists for exactly this, and this path reopened it. How should the verify step close it?
- **Answer:** The project owner chose "second code" (2026-11-11). The pending cookie records whether this browser created the account: true only when this browser's `SignUp` succeeded, or when a password sign-in proved the password and Cognito answered that the account is not confirmed; every other way of reaching verify leaves it false, and an older cookie without the record reads as false. After a correct code, an account created here goes to sign-in as before. Any other account is sent a second code (`ForgotPassword`, which works now the email is verified) and the customer is taken to the reset step to set their own password with it; that reset ends every session.
- **Effect:** A password somebody else chose never survives the real owner's verification. Every answer before a correct code is unchanged (D-160, D-179), so nothing is revealed. A customer who verifies in a browser that did not create the account, or who submitted register again for the same email in the same browser, sets a password once more. Until that reset is finished, the password chosen at sign-up still works; an abandoned reset leaves it in place (spec §6.1). Recorded as D-186; spec §6.1 and `06-api.md` updated.
- **Ask:** project owner

---

## Blocking Phase 3 — storefront redesign (plan 015)

### Q-068: Does the redesign's category menu change the category tree?
- **Status:** UNRESOLVED — raised 2026-11-12 by plan 015
- **Question:** The `tinzshop-redesign/` mockup names its menu entries differently from the category tree the shop uses (D-143, D-149). (1) It calls the Nintendo platform "Nintendo Switch 2" and "Switch 2", but the tree's platform is `nintendo-switch` ("Nintendo Switch"), and the keyword categoriser puts every Switch and Nintendo product in it, Switch 1 items included; the mockup itself labels a GuliKit controller "Nintendo Switch · จอย". (2) It has the entries "เครื่องเกมอื่น ๆ · ของเล่น" (other consoles and toys) and "สินค้าลดราคา" / "ลดราคา" (sale items), for which there is no category and no listing filter. (3) Its Switch banner lists "เคส & ฟิล์ม" (cases and screen film) as a product type, which the tree does not have. Should the tree gain a Switch 2 platform or be renamed, gain an other-consoles-and-toys platform, a sale listing and a cases type, or should the menu follow the tree?
- **Answer:** None yet.
- **Effect:** Until answered, plan 015 shows the tree's own names ("Nintendo Switch", or "Switch" where the mockup abbreviates, wherever the mockup writes "Nintendo Switch 2" or "Switch 2"), renders the other-consoles, sale and cases entries inert as designed (D-124), and adds no category, type or filter. A sale listing would be a new listing param (D-145).
- **Ask:** project owner

### Q-069: May the storefront say that kits cost less, that Switch consoles carry a shop warranty, and that pre-order customers get reminders?
- **Status:** UNRESOLVED — raised 2026-11-12 by plan 015
- **Question:** The mockup's copy states three things that no source document or decision states. (1) A kit costs less than buying its items separately: the ชุดโปรโมชั่น subtitle "ราคาถูกกว่าซื้อแยก", the hero card's "คุ้มกว่าซื้อแยก ฿790" and the tile "เครื่อง + เกม คุ้มกว่า". A kit's components and their prices are not known (Q-058), and Shopee's original price is not the sum of the parts. (2) Switch consoles carry the shop's own warranty ("เครื่องประกันร้าน"), while returns and warranty are handled case by case (Q-035, Q-038). (3) Pre-order customers are reminded before the release date and the balance due date ("แจ้งเตือนก่อนวันวางจำหน่ายและวันชำระส่วนที่เหลือ"), which neither REQ-041 nor the pre-order requirement states. Are these true, and does the shop want them said?
- **Answer:** None yet.
- **Effect:** Until answered, plan 015 leaves these phrases out and keeps the rest of each block. Each is one message key to add back.
- **Ask:** project owner (the client for 2 and 3)

### Q-070: Does the client agree that the back office is Thai only?
- **Status:** UNRESOLVED — raised 2026-11-17 by the project owner's change (D-259)
- **Question:** REQ-033, confirmed by the client, says the admin panel is usable in both Thai and English. On 2026-11-17 the project owner decided the back office does not need two languages and removed its TH/EN switch (D-259). Does the client agree that staff use the back office in Thai only?
- **Answer:** None yet.
- **Effect:** Until answered the back office is Thai only. If the client wants English back, the switch returns and `requirePermission` stops redirecting `/en/admin`; the English messages are still in place.
- **Ask:** client, via the project owner

## The MOU baseline (2026-12-03)

### Q-071: Staff sign-in: does the MOU's email code, or D-232's no second factor, stand?
- **Status:** UNRESOLVED — raised 2026-12-03 when the MOU was added as the baseline (D-288)
- **Question:** The MOU (`reference/mou-th.pdf`, version 2) promises in stage 1 that staff sign in with a one-time code sent by email, and its UAT items 1.5 and 1.6 test exactly that (a wrong or missing code is refused). Its item 1.8 says the Top-level Admin adds and deletes staff. The project owner's decisions of 2026-11-14, recorded as made at the client's request, removed the second factor (D-232), had staff sign up like customers (D-229) and replaced deleting with a role change or a block (D-230, D-234); plan 016 is built that way and `15-acceptance-criteria.md` items 1.5, 1.6 and 1.8 test it. Which one stands: is the MOU corrected before it is signed, or is an emailed sign-in code and adding and deleting staff built for stage 1?
- **Answer:** None yet.
- **Effect:** Stage 1 is due 2026-12-15 and the client signs it off against the MOU's checklist, so as it stands items 1.5, 1.6 and 1.8 would fail. Until answered the code stays as D-232 and D-234 describe, and progress reports show these three items as not matching the MOU.
- **Ask:** project owner, then the client if the MOU changes

---

## Residual items — not new questions, but not fully closed either

These came out of otherwise-resolved answers above. None blocks the phase it is filed under; each is a loose end worth tracking so it does not get lost.

| From | What is still needed | Ask |
| :--- | :--- | :--- |
| Q-018 | Who writes Thai/English translations, and the fallback when one is missing | client |
| Q-027 | An example invoice, to finalize the simplified invoice's exact fields and the export shape for the full-invoice system | client |
| Q-032 | Specific mail-relay provider and DNS access for sender authentication | client |
| Q-033 | Actually run K-Payment sandbox testing | developers |
| Q-039 | An example shipping label | client |
| Q-040 | Whether weight or dimensions is the long-term shipping-tier classification basis | client |
| Q-044 / Q-007 / Q-011 / Q-012 / Q-014 | One BigSeller data-inspection session covering stock, Excel export, and SKU examples — this single task resolves five open questions at once | client, with developer access to the account |
| Q-053 | Actual DNS/hosting account access — now blocks payment stage 1, since PROD and DEV need their addresses then (ADR-0004) | client, via the domain owner |
