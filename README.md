# APEX Healthcare

Healthcare sub-theme for [APEX](https://www.drupal.org/project/apex). Service-finder + provider grid homepage with three landing layouts (provider profile, service / specialty detail, location detail). Targets hospital systems, clinics, multi-location practices, telehealth providers, and health-info portals.

## Overview

apex_healthcare is the catalog's calming-trust sub-theme. Per the [APEX Sub-Theme Catalog](../../docs/planning/APEX-SUBTHEME-CATALOG.md):

- **Audience**: hospital systems, clinics, multi-location practices, telehealth providers, health-info portals
- **Visual identity**: Source Sans 3 humanist (single family for both display + body), trust-teal `#0d9488` primary, warm-amber `#d97706` appointment-booking accent, red reserved for emergency-only signaling
- **Homepage archetype**: Service-finder + provider grid
- **Landing layouts**: provider profile, service / specialty detail, location detail
- **Content emphasis**: person (provider), service (specialties / procedures), location (clinics, hospitals), faq (patient questions)

## Audience

Sites where patient trust and friction-free booking matter most. Drupal already powers NIH, Cleveland Clinic, Mayo Clinic, Mass General Brigham, Kaiser Permanente, and hospital systems globally. Per HIMSS 2025 patient experience research, appointment booking + real-time provider availability + telehealth integration are top patient asks; this sub-theme makes them first-class concerns rather than afterthoughts.

## Visual identity

| Aspect | Choice |
|---|---|
| Typography | Source Sans 3 (Source Sans Pro / Atkinson Hyperlegible / system fallback) — single humanist family for display + body |
| Type scale | H1 clamp(1.875rem, 2.5vw + 1rem, 2.75rem); body 16px / 1.6 line-height |
| Palette | Teal 600 `#0d9488` primary + Slate 600 `#475569` secondary + Amber 600 `#d97706` booking accent + red `#dc2626` emergency-only (overridable via `apex_schemes` for hospital-system brands) |
| Density | Scannable in directories; comfortable in detail / health-info pages |
| Reading measure | 65ch (health-literacy / plain-language readability) |
| Layout direction | LTR + RTL via logical properties |
| Accessibility | WCAG 2.2 AA baseline; AAA-leaning. 3px focus ring, 44px+ touch targets (WCAG 2.5.5), 6px border-radius (medical UI convention; reduces cognitive load), accepting-patients + virtual-visit indicators carried by colored dots (no background-color state) |

## Layouts

### Homepage — Service-finder + provider grid

Region map per the catalog:

```
[apex_top_bar — patient login + make-appointment quick links]
[apex_header — logo + emergency contact strip]
[apex_main_navigation — find a doctor / services / locations / patients & visitors / about]
[apex_hero — apex-healthcare-service-finder ("How can we help you today?")]
[apex_content_pre — featured providers (apex-healthcare-provider-card grid)]
[apex_content — services by category + recent health articles]
[apex_content_post — apex-healthcare-location-card strip + hours + contact]
[apex_footer — accessibility statement + HIPAA notice + non-discrimination]
```

### Landing layouts

| Archetype | Drupal template | Content type |
|---|---|---|
| Provider profile | `node--apex-person--full.html.twig` | apex_person |
| Service / specialty detail | `node--apex-service--full.html.twig` | apex_service |
| Location detail | `node--apex-location--full.html.twig` | apex_location |

## SDC components

Per the catalog spec — 5 components ship with apex_healthcare:

- `apex-healthcare-provider-card` — three sizes (featured / grid / compact); portrait + credentials + specialty chips + accepting-patients indicator + virtual-visit indicator + Book CTA
- `apex-healthcare-service-finder` — patient-task-first hero (search + popular specialties + emergency notice); replaces conventional marketing hero per HIMSS 2025 patient research
- `apex-healthcare-location-card` — address + phone + today's hours + map preview + ER / urgent-care badges + directions CTA
- `apex-healthcare-insurance-list` — accepted-insurance accordion (native `<details>`/`<summary>`, no JS) grouped by category; verification CTA + last-updated timestamp for credibility
- `apex-healthcare-appointment-widget` — book-an-appointment widget with appointment-type filter + next-available slots + warm-amber Book CTA + phone-as-alternative; the dominant conversion point on healthcare pages

Components live in `components/<name>/` per the [sub-theme contract](../../docs/architecture/sub-theme-contract.md#sdc-components-contract).

## Demo content

apex_healthcare's demo content pack (`content/`) imports ~50 nodes via `drush apex:import-demo apex_healthcare`:

| Content type | Count |
|---|---|
| apex_person (providers) | 15 |
| apex_service (specialties / procedures) | 10 |
| apex_location (clinics, hospitals) | 8 |
| apex_faq (patient questions) | 12 |
| apex_article (health-info content) | 5 |

## Installation

```bash
composer require drupal/apex_healthcare
drush theme:enable apex_healthcare
drush config:set system.theme default apex_healthcare
drush cr
```

The sub-theme **automatically enables every APEX module** the parent theme depends on.

To install the demo content pack:

```bash
drush apex:import-demo apex_healthcare   # Drush command shipped by W5 Phase A scaffolding
```

## Customization

Per the [APEX cascade-layer contract](../../docs/architecture/css-cascade-layers.md):

- **Plain CSS** in this sub-theme beats every `@layer apex.*` rule. Brand assertions (Source Sans 3, teal/amber palette anchors, focus-ring discipline) go here.
- **Layered CSS** (`@layer apex.base`, `@layer apex.components`, etc.) opts into a default that admin Live Editor / modules can override.

Hospital systems with strict brand standards typically swap teal primary, amber booking accent, and slate secondary via apex_schemes — the engine derives the full per-region palette from those three anchors.

## Privacy / regulatory notes

- Privacy-by-default region structure aligns with HIPAA + state health-privacy laws (Washington My Health My Data 2024+, ONC information-blocking rules).
- No tracking pixels, no third-party scripts attached by default.
- Insurance-list and appointment-widget components are designed to NOT transmit PHI client-side; they hand off to your booking / verification system at the point of explicit user action.
- Apply the [security requirements doc](../../docs/requirements/security.md) when integrating with EHR / scheduling systems.

## Dependencies

- Drupal core `^11.1`
- `apex_theme` (parent theme — auto-pulls every APEX module the parent depends on)

## Screenshots

_Pending Phase 5 docs polish per [W2 v1-readiness](../../docs/planning/workstreams/2-apex-v1-readiness.md)._

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).

## Troubleshooting

_Pending Phase 5 docs polish. For now, see [APEX-KNOWLEDGE-BASE.md](../../docs/APEX-KNOWLEDGE-BASE.md) and the [APEX briefing](../../docs/APEX-BRIEFING.md)._

## License

GPL-2.0-or-later. Part of the [APEX](https://www.drupal.org/project/apex) design system. Sub-themes are FREE per the [APEX commercial structure](../../docs/planning/workstreams/INDEX.md#commercial-structure-locked-expanded-2026-04-26).
