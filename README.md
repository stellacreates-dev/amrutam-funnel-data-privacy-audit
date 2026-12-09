# Outside-In Digital Funnel, Analytics & Privacy Hygiene Audit: Amrutam (`amrutam.co.in`)

**Scope:** Passive, outside-in evaluation of conversion flow, analytics/behavioral tracking cookies, and ISO/IEC 27001 & privacy hygiene on a live D2C Ayurvedic storefront.  
**Environment & Method:** Inspected in an Incognito browser session on a Lenovo ThinkBook 14 using standard page navigation and Chrome DevTools (no authenticated access, active vulnerability scanning, or intrusive testing).

> **Description:** An independent, outside-in teardown of `amrutam.co.in` combining digital marketing funnel thinking, browser-level analytics and cookie inspection, and ISO/IEC 27001–style privacy and script hygiene into practical, prioritized improvements.

---

## 1. Executive Summary
- **Funnel & Conversion Observation:** Uses a two-step micro-commitment modal (*"COUNT ME IN!"* / *"NO, THANKS"*) offering a 10% welcome code + Ayurvedic tips in exchange for **Name and Email**, paired with a dual D2C storefront + consultation/content ecosystem.
- **Data & Tracking Footprint:** Immediately sets analytics, behavioral replay, and ad-measurement cookies (`_ga`, `_ga_*`, `_clck`, `_clsk`, `_fbp`) alongside third-party commerce/video tooling (Shopify, GoKwik, Judge.me, `quinn.live`).
- **ISO 27001 & Privacy Hygiene Takeaway:** Tracking and session-replay cookies fire on initial load without a prior cookie consent banner, while client-side console errors/syntax issues and multiple third-party embeds highlight script/vendor hygiene opportunities.

---

## 2. Funnel & Conversion Audit (Digital Marketing Lens)
- **Two-Step Welcome Modal (*"COUNT ME IN!"* vs. *"NO, THANKS"*):** Low-friction micro-commitment framing reduces initial form intimidation and builds identity (*"Amrutam Family"*), while collecting only **Name and Email** respects data minimization. *Optimization angle:* Test delaying the modal until scroll/exit intent so cold visitors experience product value first, and check mobile form friction.
- **Storefront + Consultation / Content Journey:** Connects Ayurvedic wellness content and practitioner guidance with product discovery. *Optimization angle:* Ensure UTM parameters (`utm_source`, `utm_medium`, `utm_campaign`) stay consistent across blog-to-product and consultation transitions so paid vs. organic attribution isn't blurred.

---

## 3. Data & Tracking Hygiene (Analytics Lens)
- **Observed Cookies on Initial Load (`amrutam.co.in`):**
  - **Analytics:** `_ga`, `_ga_3...`, `_ga_...` (Google Analytics 4)
  - **Behavioral / Session Tracking:** `_clck`, `_clsk` (Microsoft Clarity)
  - **Advertising Attribution:** `_fbp` (Meta pixel browser ID)
  - **Edge / Session / App Cookies:** `__cf_*` (Cloudflare), `__Ho*`, plus storefront/app state
- **Third-Party Script & App Footprint:** Shopify storefront theme with third-party integrations including GoKwik, Judge.me, and `quinn.live` shoppable video.
- **Data Quality & Governance Risk:** Running analytics, session recording, and ad cookies immediately on arrival—alongside overlapping third-party scripts—can inflate bounce/session noise if tags misfire and creates third-party data-sharing exposure if unreviewed.

---

## 4. Privacy & Security Hygiene (ISO 27001 & Consent Lens)
| Finding | Severity | Risk & Governance Lens | Recommended Action |
| :--- | :--- | :--- | :--- |
| Analytics, replay & ad cookies set before cookie consent | **High** | Affirmative consent & purpose limitation (DPDP readiness / privacy governance) | Gate non-essential analytics/ad/replay tags behind explicit user consent |
| Multiple third-party scripts & embeds (`quinn.live`, GoKwik, Judge.me, etc.) | **Medium** | Supplier/third-party risk & data leakage control (ISO 27001 Annex A style) | Maintain an inventory of external scripts, remove unused tags, and review vendor data terms |
| Client-side console errors & syntax errors on load | **Medium** | Code/script integrity & operational reliability | Audit inline/app scripts to resolve syntax/runtime errors and prevent script conflicts |
| Name + Email lead capture on welcome modal | **Low (Good baseline)** | Data minimization | Keep fields minimal and ensure a clear Privacy Policy link sits right at form submission |

---

## 5. Prioritized 14-Day Action Plan
1. **Days 1–3:** Audit all active tags/pixels and standardize UTM naming across campaign, social, and blog-to-product links.
2. **Days 4–8:** Implement consent-gated firing for non-essential analytics/replay/ad cookies and place a clear privacy notice link at lead-capture touchpoints.
3. **Days 9–14:** Resolve high-noise client-side script/console errors and test modal timing/CTA variants against conversion and bounce metrics.
