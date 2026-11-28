# Giovetta Living — Nightly Operations Report
**Date:** 2026-11-28
**Scope:** Supplier sourcing, Shopify read-only audit, launch readiness
**Branch:** `work/giovetta-foundation`

## Shopify live audit
- Store: Giovetta Living, giovettaliving.com, Basic, PLN, Poland.
- 409 products total; 0 ACTIVE; 409 DRAFT; 0 ARCHIVED.
- 0 inventory-positive products.
- 0 published in Online Store, Shop, Google & YouTube (each publication queried separately).
- No store/product settings were changed.

## Installed apps / billing
11 apps currently installed: Messaging, WaveGo, Shopify ChatGPT MCP App, Giovetta audit read-only, GOGETTERS, Klaviyo, HubSpot, InPost by Progus, Shopify Claude Connector App, Base, ChatGPT.
GraphQL `activeSubscriptions` query returned access denied. Current app charges, trials and renewal dates are unknown. Prior report's 130+ PLN/month is unverified. Z18 created for owner billing audit; no uninstall/cancel/upgrade.

## Supplier database
SQL snapshot: 162 records, 162 distinct exact supplier names (no exact-name duplicates; aliases may remain), 54 single-dropship rows, 21 ACTIVE/CONDITIONAL single-dropship candidates (1 ACTIVE + 20 CONDITIONAL), 18 single-dropship proposals, 15 single-dropship HOLD. Statuses are not launch-ready approvals.

## New candidate: KingwayHome
German-based design-led home storage supplier (EISHO Group); woven baskets, bamboo bathroom products, closet/laundry organizers, drawer dividers, pantry/cabinet storage, kitchen accessories.
- MOQ starts 200 pcs/item; mixed-item orders across categories.
- Samples 7–15 days; lead time 45–60 days after sample approval.
- FOB or DDP to Europe offered; no public PL delivered cost/ETA.
- No single-order dropshipping or Shopify/API/XML/CSV feed found.
- Legal entity/VAT invoice, returns/warranty and country of origin per SKU not confirmed.
**Decision:** Propozycja for future bulk sourcing, not launch supplier; not counted in dropship-ready pool.
Notion: https://app.notion.com/p/426241ec5e738192a39bf484d7ab6e61

## Revalidation
### QUBO via WaveGo
WaveGo catalogue updated 27 Nov lists 799 products, B2B range €33.99–329.99 ex VAT, EU delivery 4–6 days, shipping included, all EU destinations. This is platform-published; exact PL SKU route and account not tested. Direct QUBO public prices are retail, not costs; old 2023 wholesale PDF rejected. WaveGo app installed, current billing inaccessible. Free 10 variants/1 supplier; paid tiers $24/$47/$75. **CONDITIONAL**, no SKU import or test order.
Notion: https://app.notion.com/p/410241ec5e73818a8738fa0870e2fa7e

### WaveGo
8 suppliers in public catalogue; QUBO is the best Home & Living fit. Numoco excludes Poland; Emmebi limited to Sweden/Finland; other suppliers are non-core or country-specific. Free/paid tiers and automation are platform claims, no test. **CONDITIONAL**, no upgrade.
Notion: https://app.notion.com/p/40d241ec5e7381eeb38df7c71d0d6c46

### Droppery
Official pricing pages conflict by package/channel: Markets €29/month + 1.5% handling vs Shopify page $39/month + 1.5%; Selective €59/€119/€199 monthly (5/15/30 suppliers, no order commission) vs Shopify $79/$129/$229. Annual billing ex VAT. Rivièra Maison partnership (2024) lists NL/BE/LU/DE, not Poland. Droppery app not installed.
**HOLD:** recurring commitment/handling fee and no PL shipping confirmation.
Notion: https://app.notion.com/p/40d241ec5e738197bfdbe478e64cb180

### Aromaholik
Official B2B page describes dropshipping but integrations/SLA are “on request”; no public dropship fee, shipping cost or tested stock/order sync. Warehouse near Poznań, general 24–72 h, tracking, NIP verification, no minimum value. B2B returns require prior consent and buyer-paid shipping; possible deductions up to 30%. **HOLD** pending SKU costs, stock, PL shipping cost, neutral packaging, docs and integration.
Notion: https://app.notion.com/p/419241ec5e7381e2b3c7fa85e6c471bc

## Marketing risk
Metricool read confirms a 28 Nov 18:00 post was PUBLISHED on Instagram, Facebook and TikTok. It states “nie ma u mnie produktów z Chin.” Country of wholesaler does not prove country of manufacture; no origin evidence for all products was checked. Z19 created to verify origin per launch SKU before future claims. Existing post untouched.

## Launch target
Owner decision: resume business 1.12; import 12 Polish suppliers 1–2.12; products by 3.12; launch no later than 4.12. This is a target, not a confirmed readiness state.
1. Confirm business resumption and VAT with accountant.
2. Import 12 suppliers into DRAFT, auto-publish off.
3. Audit stock, costs, shipping, returns, VAT, duplicates and margin ≥30%; account for Shopify Payments 1.95% and 1.20 PLN/order.
4. Owner approves selected SKUs, ACTIVE and Online Store publication separately.
5. Verify checkout, payments, password, shipping and legal readiness.
6. Soft launch on 4.12 only if gates pass; otherwise postpone.

## Approvals
- Resume activity/VAT.
- Import scope and selected SKU list.
- Selected product activation/publication.
- Password removal and checkout test.
- Payment/shipping/legal readiness.
- Ad accounts, placements and budget.

## Safety
No supplier messages, account registrations, contracts, purchases, app upgrades/cancellations, Shopify changes, product activations/publication, theme/tax/payment/shipping/legal changes or ads were made. Read-only research and Notion updates only.

## Sources
- KingwayHome: https://en.kingwayhome.com/
- WaveGo supplier catalogue (27 Nov): https://www.wavego.eu/european-dropshipping-suppliers
- WaveGo QUBO article: https://www.wavego.eu/sv/blogg/dropshipping-sittsackar
- QUBO direct: https://production.thequbo.com/contacts
- Droppery pricing: https://droppery.io/en/pricing-online-retailers/ ; https://droppery.io/en/packages-webshops/ ; https://droppery.io/en/shopify-pricing-exclusive-offer-monthly/
- Rivièra Maison partner shipping countries: https://droppery.io/en/riviera-maison-dropshipping-partnership/
- Aromaholik B2B: https://aromaholik.pl/oferta-hurtowa

Verification date: 2026-11-28.


## Final supplier database snapshot after this report's writes
- 163 records, 163 distinct exact names (no exact-name duplicates; aliases may remain).
- 55 records marked single dropshipping.
- 22 ACTIVE/CONDITIONAL single-dropship candidates: 1 ACTIVE + 21 CONDITIONAL.
- 18 single-dropship proposals; 15 single-dropship HOLD.
- KingwayHome is a future bulk supplier and is not included in dropship-ready count. QUBO was reclassified CONDITIONAL / single dropshipping via WaveGo based on platform-published terms, pending exact SKU and Poland profile verification.
