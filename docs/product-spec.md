# Refugio Abierto / Open Refuge — prompt final para Abacus AI Agent

Idea de Heber, 2026-12-22, en reemplazo de BadgeTrail: mapa global de comedores humanitarios y lugares donde pasar la noche gratis o a cambio de servicio social. Piloto en Boston/Arlington y Puebla, en los 10 idiomas más hablados del mundo más ruso, alemán y japonés (13 en total), con detección automática del idioma del navegador/celular. Arquitectura global. También sirve como demo para el pitch de Build For Good del 2027-01-13.

Regla de oro del proyecto: **nunca inventar lugares**. Un comedor o albergue falso puede mandar a una persona vulnerable a una puerta cerrada de noche. Datos reales de OpenStreetMap + envíos comunitarios moderados + fecha de última verificación visible en cada ficha.

---

## Prompt para pegar (copiar todo el bloque)

```text
Build and deploy a complete full-stack web app called "Refugio Abierto / Open Refuge": a global map that helps people find free hot meals, food pantries, and a safe place to sleep tonight — free, low-cost, or in exchange for clearly-described community service. Do not ask me questions; make sensible product decisions, build the whole thing in this one task, test it, deploy it, and report the deployed URL, what you verified, and known limitations.

THE GOLDEN RULE — DATA INTEGRITY AND SAFETY
- NEVER invent real listings. A fake soup kitchen or shelter can send a vulnerable person to a locked door at night.
- Real listings come from exactly two sources: (1) live OpenStreetMap data, and (2) community submissions approved by a moderator.
- Every listing shows its source and a "last verified" date. Listings not verified in 90+ days get a visible "not recently verified — call ahead" badge; 180+ days are demoted in results.
- A clearly-labeled DEMO mode with fictional listings (watermarked "DEMO — not real places") is included only so the product can be pitched; demo listings never mix with real results.
- Domestic-violence and confidential shelters: support "confidential location — call first" listings with no exact address or map pin. The submission form must warn submitters never to publish a confidential address.
- Cost transparency: every listing has cost_type = free / low_cost / service_exchange / unknown. Never label a place "free" unless the source says so. Service-exchange listings must describe exactly what is asked (tasks, hours) and are flagged for moderator review; the UI presents them neutrally and never as a condition for emergency help.
- Emergency banner by country (US: call/text 211, emergency 911; Mexico: 911) and a plain-language disclaimer: hours and availability change, call ahead when possible, this is not an emergency service.

PILOT SCOPE, GLOBAL ARCHITECTURE
- Launch pilot: Boston metro area (including Arlington, MA) and Puebla, Mexico.
- The data model and search must work for any city in the world from day one; pilot cities are just the seeded, promoted starting points.

LANGUAGE SYSTEM — TOP 10 WORLD LANGUAGES PLUS THREE (P0, required)
- Full seeker-facing UI in 13 languages: the 10 most spoken languages in the world by total speakers (Ethnologue 2026) — English (en), Mandarin Chinese in Simplified characters (zh-Hans), Hindi (hi), Spanish (es), Modern Standard Arabic (ar), French (fr), Bengali (bn), Portuguese (pt), Indonesian (id), Urdu (ur) — plus Russian (ru), German (de) and Japanese (ja).
- Automatic detection on first visit, in this order: explicit URL language parameter, saved manual choice, then the browser/phone language list (navigator.languages, with Accept-Language on first server render to avoid a language flash). Map regional variants to the supported language (es-MX/es-ES -> es, pt-BR/pt-PT -> pt, zh-CN/zh-SG -> zh-Hans, ar-EG/ar-SA -> ar, and so on). If none match, fall back to English.
- A visible language selector listing each language by its own name (English, 简体中文, हिन्दी, Español, العربية, Français, বাংলা, Português, Bahasa Indonesia, اردو, Русский, Deutsch, 日本語), never flags. Manual choice overrides detection and persists on the device.
- Complete translations, not partial: navigation, search, categories, filters, listing labels, cost and eligibility terms, forms, errors, empty states, emergency banner and disclaimer. Admin area at minimum in Spanish and English. Locale files are separate, structured resources (one per language) with an automated completeness test that fails if any key is missing in any language; missing keys fall back to English at runtime, never blank.
- Full right-to-left layout for Arabic and Urdu (dir=rtl, mirrored interface using CSS logical properties, map controls included), correct html lang/dir attributes, locale-aware dates, times, numbers and distances, and system font stacks that render Devanagari, Bengali, Arabic, Urdu and CJK scripts correctly.
- Listing names, addresses, phone numbers and opening hours always stay in their original form. Service descriptions and eligibility notes may show a machine translation only when clearly labeled as such, with the original one tap away; cost and eligibility conditions must never be silently altered by translation.
- Plain, basic-reading-level language in every translation, with a consistent glossary for meal, pantry, shelter, bed, free, low-cost and service exchange. Note in the README that translations need native-speaker review before public launch, and how contributors can submit corrections.

CORE FEATURES (P0 — all required)
1. Search by city or postal code, plus optional "use my location". Location is used only in the browser to center the map and is never stored or sent to analytics. Manual search always works without location permission. No account needed to seek help.
2. Map (Leaflet + OpenStreetMap tiles, with proper attribution) synced with a list view. Mobile-first: list-first layout with a map toggle and bottom-sheet detail, works well on cheap Android phones and slow connections. Marker clustering. The list is a full accessible alternative to the map (screen-reader friendly, keyboard navigable).
3. Live OpenStreetMap data via the Overpass API, server-side with caching and fair-use respect (bounded radius, timeouts, cached fallback): query amenity=social_facility with social_facility in {soup_kitchen, food_bank, shelter}, and use tags social_facility:for, operator, opening_hours, phone/contact:phone, website/contact:website, addr:*, wheelchair when present. Show OpenStreetMap attribution and license notice. If Overpass fails or returns nothing, show cached results or a graceful empty state with a "suggest a place" call to action — never fake data.
4. Categories and filters: hot meal, food pantry, bed/shelter, shower, clothing, day center/warming center; open now (only when hours are known; "hours unknown" is its own honest state), open today, families/children, women, men, youth, seniors, wheelchair accessible, pets allowed, no ID required, no registration required, languages spoken, cost_type (free / low-cost / service exchange), distance.
5. Listing detail: services offered, schedule, eligibility, cost or service-exchange conditions in plain language, what to bring, tap-to-call phone, directions link, source, last-verified date, share button (copy link / WhatsApp / SMS), and a "report incorrect information" button.
6. Community submissions: a simple form (place name, category, address or confidential-location flag, schedule, cost_type and conditions, eligibility, phone, website, submitter contact optional). Submissions enter a moderation queue and are NOT public until approved. Duplicate detection by name similarity and proximity warns the moderator.
7. Admin area with login: moderation queue (approve / edit / reject), listing CRUD, one-click "verify today" that stamps last_verified_at, reports queue, and CSV import/export with a documented template. Seed an admin account and tell me the credentials in your final report; force a password change note in the README.
8. Data model inspired by the Open Referral HSDS standard (organization, service, location, schedule, eligibility) so data can interoperate with 211-style directories later. Document the schema in the README.

P1 (include if credits allow, in this order)
9. PWA with offline cache of the last viewed city, so listings remain visible without data.
10. Printable one-page flyer per city with QR code, for shelters, libraries and outreach workers.
11. Large-text / high-contrast mode toggle.

DESIGN
- Warm, dignified, trustworthy. People-first language in both languages ("personas en situación de calle" / "people experiencing homelessness"), never pity imagery, no stock photos of suffering.
- Big tap targets, plain language at a basic reading level, icons always paired with text labels, WCAG AA contrast, visible focus states.
- Fast: minimal JS on first load, list renders before map tiles.

ENGINEERING
- Real database for listings, submissions, reports, verification history and cache. Seed data: pilot-city structure, demo-mode fictional listings (clearly labeled), and admin user. No fake real listings.
- Unit tests for: filter logic (especially open-now with unknown hours), cost_type labeling (unknown is never shown as free), verification-badge thresholds (90/180 days), duplicate detection, Overpass response parsing with a mocked fixture, language detection/variant mapping/fallback, and locale key completeness across all 13 languages. Run them and report results.
- README in Spanish and English: purpose, safety/data-integrity rules, local setup, environment variables, deployment, CSV template, how moderation and verification work, OpenStreetMap attribution and ODbL obligations, limitations, contributing guide. MIT license for code; data licensing explained separately. Suggest GitHub topics.
- Code exportable to a new GitHub repository named "refugio-abierto" (if taken, "open-refuge-map"). Do not request access to any existing repository.
- No analytics trackers, no ads, no third-party login for seekers, no storing of seeker location or searches.

ACCEPTANCE CHECKLIST — verify before reporting done
[ ] Search "Boston" and "Puebla" returns live OpenStreetMap results or an honest empty state with a suggest-a-place CTA — never invented listings
[ ] Filters work, including open-now vs hours-unknown, and cost_type unknown is never labeled free
[ ] Demo mode is clearly watermarked and separate from real results
[ ] A test submission stays invisible until approved in admin, then appears publicly with source and verification date
[ ] Confidential-location listing shows no pin or exact address
[ ] Report-incorrect-information flow reaches the admin queue
[ ] All 13 languages render completely (locale completeness test passes), Arabic and Urdu are fully RTL, detection works for es-MX, pt-BR and zh-CN browser settings, an unsupported language falls back to English, and manual language choice persists
[ ] Mobile layout and list-only (no map) navigation work in LTR and RTL
[ ] Tests pass; deployed URL is public

FINAL REPORT FORMAT
Deployed URL, admin credentials, feature checklist with pass/fail, how many real OpenStreetMap listings you observed for Boston and for Puebla during testing, anything credit-expensive, and known limitations.
```

---

## Después de que Abacus lo construya

1. Heber manda la URL y el reporte; Muse verifica que ningún lugar real sea inventado y que las fichas traigan fuente y fecha.
2. Exportar el código a repo nuevo `refugio-abierto`, con descripción, topics y licencia MIT.
3. Poblar el piloto con verificación humana: Boston/Arlington y Puebla, empezando por lugares que Heber o contactos puedan confirmar por teléfono.
4. Presentarlo como demo en Build For Good el 2027-01-13: problema real, mapa funcionando, plan de verificación comunitaria.

DATA REALITY CHECK — PUEBLA PILOT (verified 2026-12-22, apply on top of everything above)
- Live OpenStreetMap check (Overpass, 25 km radius): Puebla has 12 social_facility records, ZERO soup_kitchen, ZERO food_bank, and its 6 "shelter" records are schools, municipal auditoriums and auxiliary presidencies (disaster shelters, not nightly beds). Boston has 184 records, of which strictly typed: 2 soup_kitchen, 14 food_bank, 8 shelter, 1 combined.
- Therefore: (1) EXCLUDE OSM shelter records whose name/tags indicate a school, auditorium or government office unless a moderator verifies nightly beds; never present them as a place to sleep tonight. (2) The Puebla pilot must ship with the verified seed listings below, entered as moderator-approved records with source URL and last_verified set to the SOURCE date (not today), flagged "needs re-verification". (3) Acceptance update: searching "Puebla" returns at least these seeded listings plus an honest empty/partial OSM state — never school shelters.
- Seed 1: Dormitorio Municipal de Puebla (DIF Puebla Capital), 16 Oriente 207, Centro Histórico, Puebla. Nightly 19:00-07:00, free: hot dinner, breakfast, bed, hygiene. Requires official ID or CURP (staff help obtain CURP). No entry under alcohol/drug effects. Source: https://tribunanoticias.mx/puebla-refuerza-recorridos-nocturnos-para-apoyar-a-personas-sin-hogar/ (2026-12-06)
- Seed 2: Albergue "Vida Digna" (SEDIF), 9 Oriente 14, Centro, Puebla. Age 60+ only, 365 days, entry 19:00-21:00, exit 07:00, free: bed, dinner, breakfast, showers, primary medical care. CURP + ID. Phone 222 284 2567. Source: https://puebla.gob.mx/index.php/noticias/item/17292-durante-la-temporada-decembrina-sedif-refuerza-el-servicio-del-albergue-vida-digna
- Seed 3: Albergue Casa del Peregrino, 36 Poniente 3306, Nueva Aurora, Puebla. Migrant shelter since 2008; community dining ~60 meals/day Mon-Fri for older adults and vulnerable people. Entry hours unknown: show "hours unknown, call ahead". Source: https://lado.mx/noticia/22592644/ (Dec 2026)
- Seed 4: Banco de Alimentos Cáritas Puebla, Camino Viejo a Tlaxcala 209, Coronango. Food-bank distribution hub, phone 222 288 6161. Classify as food_bank with eligibility "verify first"; never promise a walk-in hot meal. Source: https://www.bapuebla.org.mx/privacidad
