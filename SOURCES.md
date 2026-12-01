# Sources

Where every fact on the association website comes from. This file is excluded from the published site (see `exclude` in `_config.yml`).

Rule for maintainers: add only what a source states, copy its wording (including names and affiliations as written there), and record the source here. If sources disagree or something is unclear, ask the steering committee instead of guessing.

Sources were consulted on 1 December 2026.

## Source list

| ID | Source | Notes |
|---|---|---|
| S2015 | https://ai.vub.ac.be/complexity/ | 2015 edition site (live) |
| S2016 | https://web.archive.org/web/20240912085505/http://wwcs2016.altervista.org/wwcswordyversion/ | 2016 site; the live site returns an error, so the Wayback Machine copy was used |
| S2017 | https://wwcs2017ed.wixsite.com/wwcs | 2017 site (live). The text extracted from this page does not make clear which affiliation belongs to which person, so no 2017 affiliations are used |
| S2018 | https://wwcs2018.github.io/ | 2018 site (live, single page) |
| S2019 | https://web.archive.org/web/20201203181325/http://wwcs2019.org/ plus the archived `/organizers/` and `/venue/` pages | 2019 site; live site returns an error |
| S2020 | https://wwcs2020.github.io/ : home, `/venue/`, `/speakers/`, `/projects/`, `/sponsors/` | No committees page exists on this site |
| S2022 | https://wwcs2022.github.io/ : home, `/venue/`, `/speakers/`, `/committees/` | `/projects/` is empty |
| S2023 | https://wwcs2023.github.io/ : home, `/venue/`, `/speakers/`, `/committees/` | `/projects/` is empty |
| S2024 | https://wwcs2024.github.io/ : home, `/venue/`, `/speakers/`, `/committees/`, `/projects/` | |
| S2025 | https://wwcs2025.github.io/ : home, `/venue/`, `/speakers/`, `/committees/`, `/projects/` | |
| S2026 | https://wwcs2026.github.io/ : home, `/about/`, `/venue/`, `/speakers/`, `/committees/`, `/projects/` | |
| S2027 | This repository before the redesign (commit `1552e15`): `index.md`, `speakers.md`, `committees.md`, `about.md`, `assets/image26/gallery/` | Same content as https://wwcs2027.github.io/ |
| FR | Briñas-Pascual & Rosillo-Rodes (2026), *Frontiers in Complex Systems* 4:1856624, https://doi.org/10.3389/fcpxs.2026.1856624 | Perspective article on the WWCS |
| CR | Crossref metadata, https://api.crossref.org/works/{DOI} | Author lists, titles, volumes and pages of the publications |
| AX | arXiv metadata, https://export.arxiv.org/api/query?id_list=2511.17247 | Author list of the signed networks preprint (not in Crossref) |
| USER | The user, in conversation | Contact email, logo files, site URL |

## Site-wide

| Fact | Source |
|---|---|
| Contact email `wwcs.steering@proton.me` | USER |
| Logo (`assets/WWCS_10Years_*.png`) | USER |
| Site URL `winter-workshop-complex-systems.github.io` | USER |
| Bluesky, Twitter and LinkedIn handles | S2027 (`_config.yml` and `index.md` before the redesign) |
| Tagline "self-organised community… since 2015" | FR (title: "self-organised community building"); 2015 start: S2015 |

## Home (`index.md`)

| Fact | Source |
|---|---|
| Week-long workshop where young researchers worldwide work on interdisciplinary projects | S2027 `index.md`; "self-organised": FR |
| Around fifty participants, mostly PhD students | FR (participation "stabilised at approximately 50 attendees"; predoctoral students "form the core of the group") |
| Projects presented at the end of the week | S2027 `about.md` |
| Projects have led to publications | S2027 `about.md`; FR Table 1 |
| Created by early-career researchers | S2027 `about.md` |
| Organizing committee includes former participants; steering committee members rotate | FR |
| "~50 participants per edition (current target)" | FR ("the target figure established by the current SC") |
| "8 host countries" | Counted from the edition pages: Belgium, Spain, Serbia, Netherlands, Poland, Switzerland, France, Italy |
| 2022 Complex Systems Society Service Award | S2027 `about.md` |
| Next edition box | `_editions/2027.md` (see below) |

## About (`about.md`)

| Section | Source |
|---|---|
| Intro, "Our values" | Adapted from S2027 `about.md` (lightly reworded; typos "cientific" and "communtity" fixed). Added link to the eLife paper: FR Table 1 / CR. International Interactions link was already in S2027 `about.md` |
| "How a workshop week works" | FR (daily keynotes, tutorials, project work most afternoons; public presentation at the end; ~50 attendees; career stages). "Free to propose projects and discuss them before the workshop": S2020 / S2023 about pages |
| "How the WWCS is organised" | FR (OC and SC roles, at least one OC member must have attended, three-edition maximum term, call announced during the workshop, OC chosen within a month, spring/summer preparation, September call, January–February timing) |
| Origin at the SFI Summer School 2014, group became part of the Steering Committee | S2027 `about.md` |
| First edition in Brussels, January 2015 | S2015 |
| Twenty participants in the first edition | FR |
| CSS Service Award 2022, Complex Systems Conference in Palma | S2027 `about.md` |
| Frontiers article, "written within the steering committee" | FR (author note: "conducted in the context of the Steering Committee") |
| Award image | S2027 (`assets/image26/award.jpeg`, copied to `assets/award.jpeg`) |

## People (`people.md`, `_data/people.yml`)

| Fact | Source |
|---|---|
| No permanent central authority; SC and OC roles; three-edition maximum | FR |
| Current steering committee | `_editions/2027.md` steering list (S2027 `committees.md`) |
| Past steering committee members | Computed from the steering lists of all edition pages |
| Organizing committees table | Computed from the organizing lists of all edition pages |
| Photos in `assets/people/` | S2027 (`assets/image26/committees/`, `assets/image27/committees/`) |
| Affiliations in `_data/people.yml` | As written on S2027 `committees.md` for people listed there; otherwise S2026 `/committees/` |
| Personal links for Emma Fraxanet and Elena Candellone | S2024 `/committees/` |
| "Jaume Llabrés" (S2027) and "Jaume Llabrés Rubio" (S2026) treated as the same person (same photo) | S2026, S2027 |

## Outputs (`outputs.md`)

| Fact | Source |
|---|---|
| Projects presented at the end, often continued afterwards | S2027 `about.md`; S2019 home ("WWCS projects are often continued afterwards") |
| List of publications | FR Table 1 (8 entries) plus the International Interactions paper linked as a WWCS output in S2027 `about.md` |
| Authors, titles, journals, volumes, pages, years | CR for all DOIs; AX for arXiv:2511.17247 |
| Frontiers article citation | CR |

## Editions (`editions.md`, `_editions/*.md`)

All names, affiliations, titles and project teams are copied as written in the source, including the source's own spelling.

| Edition | Field | Source |
|---|---|---|
| All | Edition numbers | **Not shown** (USER decision, 1 Dec 2026): the sources disagree. The edition sites count 2020–2026 as the 6th–11th, S2027 calls 2027 the 13th, and FR calls 2026 the 12th |
| 2015 | Dates, venue, speakers, organisers | S2015 |
| 2015 | 20 participants | FR |
| 2016 | Dates, venue, speakers, advisory board, organising and steering committees, sponsors | S2016 |
| 2017 | Dates, venue, 40 participants, speakers, organizers, steering committee, sponsors | S2017 (no affiliations, see above) |
| 2018 | Dates, venue (Minnaert Building, Utrecht University), speakers and their affiliations (from their bios), steering committee and affiliations, Friday programme (used as project list), 88 responses | S2018 |
| 2018 | Organizing committee (Selakovic, Peel, Feng, Garcia-Bernardo) and affiliations | Names and affiliations: S2018 ("Contact us" section). That they were the organizing committee: USER |
| 2019 | Dates, venue (Fian Hotel), speakers and their affiliations (from bios), organizing and steering committees | S2019 |
| 2020 | Dates, venue description and link, speakers, affiliations (from bios), talk titles, projects and teams, sponsors (from logos), "presented during the last day at EPFL" | S2020 |
| 2022 | Name "Besançon" for the edition | USER (the name used on S2023–S2027); venue in Arc-et-Senans and transfer from Besançon: S2022 |
| 2022 | Dates, venue and UNESCO/Ledoux description, speakers and affiliations, organizing committee (called "Scientific Committee" on the site), steering committee | S2022 |
| 2023 | Dates, venue, speakers and affiliations (from bios), organizing committee (called "Scientific Committee"), steering committee | S2023 |
| 2024 | Dates, location ("Catalan Pyrenees", "Vall d'en Bas"), venues, speakers and affiliations (from bios), organizing committee (called "Scientific Committee"), steering committee, projects | S2024 |
| 2024 | "Marked the 10th anniversary" | FR |
| 2024 | Country Spain | FR funding statement ("El Rourell at La Vall d'en Bas (Spain)") |
| 2025 | Dates, venue, speakers and affiliations (from bios), organizing committee (called "Scientific Committee"), steering committee, projects | S2025 |
| 2026 | Dates, venue, speakers and affiliations (from bios), organizing and steering committees, projects | S2026 |
| 2026 | Photos and captions | S2027 `assets/image26/gallery/` and the alt texts in S2027 `gallery.md` |
| 2027 | Dates, venue, website, speakers, organizing and steering committees | S2027 |

Speakers listed without an affiliation are ones whose source gives none clearly: all 2017 speakers, André de Roos (2023), Marta Sales Pardo (2024), Luis F Seoane (2026) and the 2027 speakers.

## Not included because the sources are unclear

- **2017 affiliations.** See the S2017 note above.
- **2020 committees.** S2020 has no committees page.
- **Edition numbers and a possible 2021 edition.** No 2021 site was found, but FR mentions a "brief decline" during COVID-19 and online or hybrid editions. Edition numbers are not shown (see above).

## Corrections to source text

The user approved fixing obvious typos (1 December 2026). Each fix:

| Edition | Source text | Shown as |
|---|---|---|
| 2018 project | "as a emerging" | "as an emerging" |
| 2018 project | "serotpyes" | "serotypes" |
| 2018 project | "paraside" | "parasite" |
| 2020 project team | "Muhmmad" | "Muhammad" |
| 2020 project team | "MassimoStella" | "Massimo Stella" |
| 2025 project | "NeuroMofits" | "NeuroMotifs" |
| 2026 committee | "Universitat Politècnica de Cataluyna" | "Universitat Politècnica de Catalunya" |
| 2026 photo caption | "Work in progres" | "Work in progress" |
| 2026 photo caption | "Serra de Tamuntana" | "Serra de Tramuntana" (spelling used on S2026 `/venue/`) |
| About | "cientific", "communtity" | "scientific", "community" |

Not changed, because the intended wording is not certain: "Ecological interaction determine role of species…" (2018) and "by decreasing effect group size" (2026).
