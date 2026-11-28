# Dois por Um: redesigning the digital side of a printed guide

**Product design study: a new website and a companion app prototype for a São Paulo guide of 2-for-1 offers that has existed in print for 15 years.**

[Website](https://dois-por-um-guia.vercel.app) · [App prototype](https://dois-por-um-guia.vercel.app/prototipo)

> **Status:** study project, not commissioned by or affiliated with the company. The website is a staging version, not the official one. The prototype uses sample data and has not been tested with people yet. Interface in Brazilian Portuguese.
>
> This repository is a showcase: it presents the project. The code is private.

![The home page with the 3D book next to the first screen of the app](docs/images/decision-1.webp)

## The problem

The guide competes with apps rated 4.5 to 4.9 stars, while its own app had 2.4 on the Play Store and 3.4 on the App Store (read in October 2026). Store reviews had asked for years for better filters, sharing and a view of the savings.

## My role

**Product Designer:** research, design, product direction and copy. I directed the design and had it implemented in code with Claude Code.

## Process

Desk research, store reviews, a benchmark of three competitors, a survey and five interviews, then How Might We questions and jobs to be done, prototyping in code and an AI assisted evaluation.

## Key decisions

**1. The book leads, the app follows.** The physical guide is what competitors mostly lack, so every place says the offer needs it. A digital voucher appears only as a proposal, and is labelled as one.

**2. One visual language for site, app and print.** Three brand colours, two typefaces and the wordmark drawn as a vector.

![Site sections and app screens in the same visual language](docs/images/decision-2.webp)

**3. Map first, list second.** Exploring and filtering happen with the map open, and the pins respond at the same time.

![Map explorer with the list drawer and filters](docs/images/decision-3.webp)

## Results so far

| What | Current | Redesign | How it was read |
|---|---|---|---|
| Main content visible on a phone | 11.1 s | 1.7 s | Lighthouse, median of 3 runs |
| Interview needs met by the app | none in full | all 10 shown | AI reading, with evidence |

Limits: blocking time went up with the animations and the 3D book. The AI that evaluated the work also helped build it. "Met" means the flow is shown, not that the data exists. **No test with people yet**, which is the next step.

Built with Astro, TypeScript, GSAP, Three.js and MapLibre.

Brands, logos and photos belong to their owners and are used here only to illustrate the project.

---

**Em português:** estudo de Product Design, sem vínculo com a empresa, com novo site e protótipo de app para o Guia Dois por Um. Pesquisa, decisões e avaliação acima; ainda sem teste com pessoas.
