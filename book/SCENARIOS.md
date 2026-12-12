# Scenario Replacement Brief

The book's worked scenarios are being replaced so that none shares a domain with an existing textbook that covers similar topics. Your job is to rewrite your assigned chapters so the old scenario is gone completely and the new one carries the same teaching load at least as well.

Read first: /home/user/autoform/book/BRIEF.md (ground rules, format; note its outline now shows the NEW section titles) and /home/user/autoform/book/EDITORIAL.md (quality bar; all of it still applies).

## Replacement table

| Chapter | Old scenario (remove every trace) | New scenario | New section heading |
|---|---|---|---|
| 1 to 5, front matter, Part I page | Lecture-transcription start-up | Receipt-scanning start-up (see canon below) | `## 1.1 A Motivating Example: A Receipt-Scanning Start-up` |
| 6 | Self-help legal-information chatbot | A math tutoring assistant offered by a school district to high-school students | `## 6.1 Scenario: A Math Tutoring Assistant` |
| 7, 8, 9 (one shared scenario, company Tidewater Wellness) | Fall detection with a smartwatch | Drowsiness alerts for long-haul truck drivers, using a cab-mounted camera and steering signals | `## 7.1 Scenario: Drowsiness Alerts for a Trucking Fleet` |
| 10 | Detecting credit-card fraud | Screening parcels at a customs sorting hub: scanner images scored while the parcel is on the conveyor, rare contraband, human inspectors | `## 10.1 Scenario: Screening Parcels at a Customs Hub` |
| 11 | Augmented-reality translation | A hands-free voice assistant for warehouse pickers, on a headset with patchy connectivity | `## 11.1 Scenario: A Voice Assistant for Warehouse Pickers` |
| 12 | Home-value prediction | Delivery-time estimates for a grocery delivery service | `## 12.1 Scenario: Delivery-Time Estimates for a Grocery Service` |
| 13 | Photo hosting and search at large scale | A music-streaming service with search and recommendations | `## 13.1 Scenario: Music Streaming with Search at Large Scale` |
| 14 | Blogging platform with a spam filter | An online marketplace with a classifier that screens new listings for prohibited or low-quality items | `## 14.1 Scenario: A Marketplace with a Listing Screener` |
| 16 | Cancer prognosis support | Screening retinal photographs for diabetic eye disease in primary-care clinics | `## 16.1 Scenario: Screening Retinal Images for Eye Disease` |
| 17 | Inventory management | Demand forecasting and bike rebalancing for a city bike-share network | `## 17.1 Scenario: Rebalancing a Bike-Share Network` |
| 19 | Meeting minutes for video calls | Suggested replies in a customer-support console used by human agents | `## 19.2 Scenario: Suggested Replies in a Support Console` |
| 22 | Automated delivery robots | Crop-monitoring drones sold as a service to farms | `## 22.1 Scenario: Crop-Monitoring Drones` |
| 24 | Debugging a loan decision | Debugging an insurance premium quote that a customer disputes | `## 24.1 Scenario: Debugging an Insurance Quote` |
| 26 | Mortgage applications | Tenant screening for rental housing | `## 26.1 Scenario: Tenant Screening for Rental Housing` |
| 27 | Content moderation for a community forum | Phishing detection in a corporate mail gateway | `## 27.1 Scenario: Phishing Detection for a Mail Gateway` |

Chapters 8 and 9 reuse Chapter 7's scenario throughout (FMEA table, fault tree, architecture decisions, code); rewrite all three chapters around the trucking scenario with one consistent invented company, and rework the hazard analysis and the on-device versus cloud design discussion so they are right for a cab-mounted device.

Other chapters without a row keep their scenarios, but must drop or rewrite any passing example that belongs to an old scenario in the table (for instance a paragraph elsewhere that mentions fall detection or mortgage lending as its illustration), and any cross-reference to another chapter's scenario must name the NEW one.

## Canon for the Part I running example (Chapters 1 to 5)

A four-person start-up builds a service for small businesses and the bookkeeping firms that serve them: an owner photographs a receipt or supplier invoice, and the service turns it into a categorized bookkeeping entry ready for export to accounting software.

- People (unchanged): Marisol, co-founder and product lead; Dev, co-founder and engineer; Priya, data scientist; Tomas, designer.
- Customers: bookkeeping firms pay per client company per month.
- Components: a phone capture app; a text-extraction model that reads the photographed document (self-hosted at first, later upgraded); a rule-based field parser, not learned, that finds totals, dates, tax, and line items; a learned expense categorizer added later; a review screen where a bookkeeper confirms or corrects entries; an export to accounting software; storage for images and entries. Every stored entry carries a `model_version` field, added after the first model upgrade.
- Where the old text relied on a property of audio or transcripts (timestamps, pauses, speaker accents, technical vocabulary), find the natural counterpart in documents (bounding boxes or amounts in cents versus currency units, faded thermal paper, handwritten totals, foreign currencies and tax formats, crumpled or cropped photos) and rework the example so it is technically right for the new domain. Do not transliterate mechanically.
- Chapter 1 section 1.1 defines the canon in full. Chapters 2 to 5 must not contradict it or invent extra product features beyond the component list above.

## How to do the rewrite

1. Read the whole chapter. List every place the old scenario appears: the scenario section, later callbacks, tables, code (identifiers, column names, comments), worked numbers, the Summary.
2. Design the new scenario so it supports every teaching point the old one carried. Give it its own invented organization and people, with names not used elsewhere in your chapters. Keep numbers illustrative and labeled as such, and make all arithmetic consistent.
3. Rewrite those passages in full. The domain details must be technically plausible for the new domain: its real failure modes, data sources, stakeholders, and costs of error. A reader should not be able to tell the chapter once used a different example.
4. Leave scenario-independent teaching text alone unless it needs a small bridge.
5. Afterwards grep your files for leftover vocabulary from the old scenario and remove it.

Constraints: keep all other section headings exactly; keep each chapter at 4,000 words or more; edit only your assigned files; do not rebuild the book.

Report (under 150 words): per file, final word count, the name of the invented organization, and anything in OTHER chapters you noticed that refers to your old scenario.
