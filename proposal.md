# Dot Bookstore — Website Overhaul Proposal

**Author:** Kamel Basher Kamel Ali 
**Live Starter Site:** https://kamel135.github.io/dot-bookstore-page/  
**Date:** January 1, 2027

---

## 1. Today's Site

The current Dot Bookstore site is a minimal static landing page hosted on GitHub Pages (`index.html` and `style.css`). It displays only a hero banner ("Welcome to Dot Bookstore — Books for every reader, delivered to your door.") and a short footer ("Dot Bookstore · Cairo"). While it loads quickly due to its simplicity, it lacks a book catalog, search/filtering, an About section, a "Notify me" lead-capture form, and essential SEO metadata such as a meta description.

---

## 2. Lighthouse Audit (Baseline — Mobile)

The baseline audit was run in Chrome Incognito (Mobile mode) against the live GitHub Pages URL:

| Category | Score | Key Observation |
| :--- | :---: | :--- |
| **Performance** | 99 | Fast load time on the minimal starter page; must be protected as images and catalog data are added. |
| **Accessibility** | 100 | Clean semantic structure and good contrast on the hero banner; must be maintained with form labels and image `alt` text. |
| **Best Practices** | 96 | Mostly compliant over HTTPS; minor browser/console or security header improvements remain. |
| **SEO** | 90 | Missing `<meta name="description">` and structured metadata, limiting search engine snippet quality. |

![Lighthouse Baseline Audit](images/lighthouse-before.png)

---

## 3. Three Measurable Goals

1. **Reach SEO 100 on Mobile Lighthouse** by adding a clear `<meta name="description">`, proper heading hierarchy, semantic landmarks, and descriptive `alt` text for all book covers.
2. **Maintain Performance ≥ 95 on Mobile Lighthouse** even after adding book cover images and catalog cards, by resizing and compressing images (WebP) and using `loading="lazy"`.
3. **Achieve Best Practices 100 and Accessibility 100** across all new sections (About, Book Catalog, and "Notify me" form) with accessible labels, keyboard navigation, and zero console errors.

---

## 4. Proposed Site

The overhauled Dot Bookstore website will include:
- **Hero & Navigation Bar:** Clear branding, quick links (Home, Catalog, About, Notify Me), and a mobile-friendly responsive layout.
- **Featured Book Catalog:** A responsive grid of books with compressed cover images, titles, authors, prices in EGP, and category tags.
- **About Section:** Store story, Cairo location details, and delivery coverage.
- **"Notify Me" Lead-Capture Form:** An accessible email/interest form connected to a lightweight backend API so readers can subscribe to new arrivals and restocks.

---

## 5. Tools & Tech Stack

- **Frontend:** Semantic HTML5, responsive CSS3 (Flexbox/Grid), and vanilla JavaScript for interactive filtering and form validation.
- **Hosting & CI:** GitHub Pages for static frontend hosting, with GitHub Actions or manual Lighthouse checks before merging.
- **Backend (for Notify Me & Catalog API):** Lightweight REST API (e.g., Node.js/Express or serverless function) with a database to store subscriber emails and inventory.
- **Version Control & QA:** Git, GitHub (branches, Pull Requests, code reviews), Chrome DevTools, and Lighthouse.

---

## 6. Implementation Plan

1. **Phase 1 — Static Foundation & SEO:** Build the responsive layout, navigation, About section, and full SEO metadata (`meta description`, Open Graph tags, semantic HTML).
2. **Phase 2 — Book Catalog & Media Optimization:** Add the catalog grid with optimized WebP book covers, lazy loading, and client-side category filtering.
3. **Phase 3 — Dynamic "Notify Me" Form & API Integration:** Connect the "Notify me" form to a backend endpoint with validation, error handling, and confirmation feedback, then run a final Lighthouse audit.

---

## 7. How We Work (Git & GitHub Workflow)

- **`main` stays deployable:** No direct commits to `main`.
- **Feature branches:** Every change is developed on a dedicated branch (e.g., `docs/overhaul-proposal`, `feat/catalog-grid`, `fix/seo-meta`).
- **Pull Requests & Reviews:** All branches are merged via Pull Requests with at least one review comment and follow-up fix commit before merging.
- **Small, clear commits:** Each commit describes one logical change so history is easy to audit or revert.

---

## 8. Risks & Mitigations

- **Image bloat hurting Performance:** Adding book covers can slow down Mobile LCP. *Mitigation:* Resize covers to display dimensions, export as WebP, and enforce Lighthouse checks on every PR.
- **Scope creep:** Trying to build full e-commerce checkout in Sprint 1 could delay launch. *Mitigation:* Keep Phase 1–3 focused on discovery and lead capture ("Notify me") before adding payments.
- **Form spam or invalid emails:** Public forms can receive junk submissions. *Mitigation:* Add HTML5 + server-side email validation and basic rate limiting on the API endpoint.
- **Mobile layout regressions:** New catalog grids can break on small screens. *Mitigation:* Test on mobile viewports in Chrome DevTools before every merge.

---

## Part A Answers

### 1. Static vs. Full-stack
The **About page** can remain **static** because store information, location, and delivery policies change infrequently and load fastest as plain HTML/CSS. The **Book Catalog** can start as static or statically generated pages for speed and SEO, but as inventory and prices change frequently, it benefits from a **full-stack** backend/database so staff can update stock without redeploying code. The **"Notify me" form** requires a **full-stack** setup (a backend API and database or third-party form service) because static HTML alone cannot securely store user emails, validate submissions server-side, or send automated notifications.

### 2. Spot the Problem
First, the **SEO score is 90** because the page is missing a `<meta name="description">` tag, which hurts prospective readers searching on Google by showing uninformative snippets; adding a concise meta description fixes this immediately. Second, the **Best Practices score is 96** rather than 100, which can signal minor browser or configuration issues that affect trust and stability for all visitors; auditing the Best Practices details in Lighthouse and resolving flagged items brings it to 100. Third, while **Performance is currently 99**, the starter page has no images or catalog content yet, so unoptimized hero/book images in the overhaul would hurt mobile users on slower networks; resizing, compressing images to WebP, and using lazy loading prevents LCP regressions.

### 3. Plan
The team should build the **static layout, About section, and SEO/accessibility foundation first** so the live site immediately looks complete and scores 100 on SEO and Accessibility. Second, they should build the **responsive Book Catalog with optimized images** so visitors can browse available titles without degrading mobile performance. Third, they should implement the **"Notify me" form and backend API** to capture leads once the storefront is ready. Throughout all three phases, the team should work on separate feature branches, open Pull Requests into `main`, review each other's code with actionable comments, push fix commits on the same branch, and only merge after checks pass.