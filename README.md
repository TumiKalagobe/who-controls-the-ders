# who-controls-the-ders

**Status: concept stage.** There is no working code here yet. This repository sets out what I plan to build, so that people who know the field can comment before anything is built.

## The problem

About 675,000 South African homes had solar by 2025 (Stats SA), and rooftop solar capacity has passed 8 GW (NTCSA, 2026). Many of those homes also have batteries. Together they could help the grid through the evening peak and pay their owners for doing it.

There is no shared, public way to do that yet. Today an aggregator typically reaches each battery through the inverter brand's own cloud, under a private agreement. That tends to keep the market to a few large aggregators and a few large brands, and it leaves the household with little say over who can charge or discharge its battery.

The risk of that default is already visible. In November 2024 Deye remotely switched off inverters in the US, the UK and Pakistan. In May 2025 Reuters reported undocumented communication devices in Chinese-made inverters. Whoever controls the device controls the battery.

The IRP 2025 plans for 16,000 MW of distributed generation by 2039, so the rules on who controls household batteries will be set in the next few years. I think they should rest on open plumbing that anyone can check.

## The idea: HTTPS for household batteries

The internet runs on open protocols that nobody owns. Any browser can talk to any website, and HTTPS lets you trust the connection without having to trust a particular company.

This project aims for the same thing in aggregating and dispatching distributed energy resources: plumbing that everyone trusts. Any aggregator should be able to take part, including a small one bringing in smaller inverter brands, as long as its devices pass a public standard. The household stays in control of what its battery does and who sees its data.

The project builds on standards already in use, as a South African profile, rather than adding a new protocol:

- **IEEE 2030.5-2023** (Smart Energy Profile Application Protocol): the application protocol for managing customer energy resources, including demand response, pricing and distributed generation.
- **OpenADR 3.0**: for sending programmes, events and prices from a utility or aggregator to the devices that respond.
- **SunSpec Modbus**: the open standard for local communication with solar inverters and storage, referenced in IEEE 1547-2018.

## Who it's for

- **Aggregators**, large and small, who want to enrol and dispatch household batteries without a private deal with every inverter brand.
- **Device makers**, who would rather pass one public test than build many private integrations.
- **Utilities, municipalities and regulators**, who need to trust that a dispatched battery does what was promised and that the household agreed to it. The project is built to give them that assurance.
- **Households**, whose consent sits at the centre of every spec.

None of them should have to trust a single company for this to work.

## What's in the repository

Five parts, all at concept stage:

1. **Household consent spec (draft v0, for comment):** how a household says yes to dispatch, for which hours, down to what minimum charge level, with the right to withdraw at any time and control over who reads its data. My master's fieldwork at Wits will shape the final version, so v0 sets out the open questions more than the answers.
2. **Enrolment, dispatch and telemetry spec:** how a device joins an aggregator, how dispatch instructions reach it, and what it reports back, as a South African profile of the standards above.
3. **Device compliance test suite:** the gatekeeper a device must pass to join. It checks that the device speaks the protocol properly and respects the household's consent settings, much as a browser refuses a site whose certificate doesn't check out.
4. **Reference adapters (outline only):** how existing inverter interfaces could map onto the profile. Outlined here and built later.
5. **Simulator:** a few hundred simulated homes, so that anyone can watch an enrolment and a dispatch run end to end without hardware.

Alongside the specs sits an open inventory of the national and municipal rules that touch household batteries, with a source for every row.

**Licences:** Apache 2.0 for code, CC BY 4.0 for specs, documents and data.

## How to contribute

Open an issue to comment on a spec, flag a rule I've missed or suggest a change. Each spec will list its open questions at the top. Comments on the consent spec are most useful from installers, aggregators, metro officials and battery owners.

## What is public and what stays private

The specs, the test suite, the simulator and the rules inventory are public and developed in the open. Interview recordings and transcripts from my research stay confidential under Wits ethics and will never be published. Findings drawn from them will be, without identifying anyone.

## Scope and pilot milestones

**Goal:** show that an open profile, a public test suite and owner-held consent can let any compliant aggregator take part.

**In scope for the pilot:**

- All five parts specified, the test suite included
- Consent spec v0 and the enrolment, dispatch and telemetry spec v0 published for comment
- The simulator running an enrolment and a dispatch end to end
- Reference adapters outlined

**Out of scope:** hardware, live dispatch on the grid, commercial offers and any partnership with a particular brand.

**Milestones:**

- **June to August 2027:** specs v0 (scope and open questions) and the test suite spec published for comment.
- **September to November 2027:** fieldwork interviews with regulators, metro officials, installers and aggregators, and the simulator running a first dispatch.
- **December 2027 to February 2028:** consent spec content drafted from what the fieldwork shows.
- **March to May 2028:** specs and test suite v1 published, with a policy brief for the people who write the rules.

The dates follow my Wits research timeline, so the consent spec's content waits for the fieldwork.

## Sources

- Solar households: [Stats SA, General Household Survey 2025](https://www.statssa.gov.za/publications/P0318/P03182025.pdf)
- Rooftop solar capacity: NTCSA, as reported in [Engineering News, 19 June 2026](https://www.engineeringnews.co.za/article/capacity-of-rooftop-solar-installed-in-south-africa-has-passed-8gw-mark-2026-06-19)
- Distributed generation target: [Integrated Resource Plan 2025, gazetted October 2025](https://www.gov.za/documents/notices/electricity-regulation-act-integrated-resource-plan-2025-28-oct-2025)
- Deye remote shutdown: [BornCity, 28 November 2024](https://borncity.com/win/2024/11/28/deye-deactivates-solar-inverters-in-usa-uk-and-pakistan/)
- Communication devices in inverters: Reuters, May 2025, as reported in [pv magazine, 14 May 2025](https://www.pv-magazine.com/2025/05/14/hidden-devices-found-in-chinese-made-inverters-in-the-us-reports-reuters/)
- Standards: [IEEE 2030.5-2023](https://standards.ieee.org/ieee/2030.5/11216/), [OpenADR 3.0](https://www.openadr.org/openadr-3-0), [SunSpec Modbus](https://sunspec.org/sunspec-modbus/) 
