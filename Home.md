# ISO2-2026-Grupo3A102-Testing-P1 · Parking

Problem 1 (ET.02.02) of the second theoretical exercise of Software Engineering II (UCLM, 2026/27), group 3A1.02. The program calculates the total cost of a parking stay from entry and exit date/time objects (first 30 minutes free, then €0.05/min, capped at €20 per day). It is a Maven project: the program is on `develop`, and the JUnit tests of Step 3 go on a `hotfix` branch created from `develop`.

Main repository of the team: [2026-ISO2-3A1.02](https://github.com/igrt08-uclm/2026-ISO2-3A1.02) · [Testing Part](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/wiki/Testing-Part)

## Who does each step

| Step | Subgroup | Members (GitHub username) | Issue | Result |
|---|---|---|---|---|
| Step 1 – Program | Pair 1 | Marcos Loro Carrasco (`MarcosLorCar`), Ignacio Romero Torres (`igrt08-uclm`) | [#156](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/156) | Code on `develop` |
| Step 2 – Test design | Pair 2 | Adam Gouram El Bouhali (`AdamGouram`), Javier Villanueva Crespo (`JavierVilla5`) | [#157](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/157) | PDF [ISO2-2026-Grupo3A102-Testing-P1.pdf](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/blob/develop/ISO2-2026-Grupo3A102-Testing-P1.pdf) on `develop` |
| Step 3 – JUnit tests | Pair 3 | Denis-Alexandru Ionescu Telibasa (`DenisIonescu`), Rodrigo Muñoz Martín (`RodrigoMunozMartin`), David Calzado Olmo (`DavidCOAlmagro`) | [#158](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/158) | Tests on `develop`; Surefire and JaCoCo results in [[Test reports]] |

All the T2 issues of the team are in the main repository: [#155](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/155) and its sub-issues.

## Testing repositories

- **P1 · Parking (this repo):** [ISO2-2026-Grupo3A102-Testing-P1](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1)
- **P2 · Scholarships:** [ISO2-2026-Grupo3A102-Testing-P2](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2)
- **P3 · Irrigation:** [ISO2-2026-Grupo3A102-Testing-P3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3)

## AI usage in Problem 1

All AI tools used are cloud-hosted services, so their quantization is **not disclosed** by the providers. All generated code, test tables, and JUnit tests were reviewed and verified with Maven, Surefire, and JaCoCo.

| Step | Member | Tool | Model(s) | Quantization | Purpose |
|---|---|---|---|---|---|
| Step 1 – Program | Marcos Loro Carrasco (`MarcosLorCar`) | Antigravity, Codex | Cloud Gemini (Gemini 4 Neon / Hydrogen); GPT-6.2 Astra (Codex) | Not disclosed | Drafting the Parking program structure and CLI, and reviewing documentation/release updates |
| Step 1 – Program | Ignacio Romero Torres (`igrt08-uclm`) | Mainly manual; DeepSeek via `freellmapi` | DeepSeek (free API via `freellmapi`) | Not disclosed | Manual implementation and occasional checks |
| Step 2 – Test design | Adam Gouram (`AdamGouram`) | Claude Code, Codex, Antigravity | Cloud Claude (Opus 5.5 / Sonnet 5.5); GPT-6.2-sol (Codex); Gemini 4 Neon (Antigravity) | Not disclosed | Designing equivalence classes, boundary values, test tables, and PDF |
| Step 2 – Test design | Javier Villanueva (`JavierVilla5`) | Claude Code | Cloud Claude (Opus 5.5 / Sonnet 5.5) | Not disclosed | Designing equivalence classes, boundary values, test tables, and PDF |
| Step 3 – JUnit tests | David Calzado (`DavidCOAlmagro`) | Claude Code | Cloud Claude (Opus 5.5 / Sonnet 5.5 / Haiku 5.5) | Not disclosed | Generating JUnit tests from the test design and verifying JaCoCo coverage |
| Step 3 – JUnit tests | Rodrigo Muñoz (`RodrigoMunozMartin`) | Claude Code | Cloud Claude (Opus 5.5) | Not disclosed | Follow-up of Pair 3 work only |
| Support (any step) | David Calzado (`DavidCOAlmagro`) | Codex | GPT-6.2-sol | Not disclosed | Supporting tasks and review of the repository and the T2 document |

## Pages

| Page | What you will find |
|---|---|
| [[Planning]] | Plan to follow, tasks of Step 1, dates and how we work |
| [[Traceability]] | What has been done, when, by whom, and what is pending |
| [[Time tracking]] | Real hours worked per task, step and member |
| [[Test reports]] | Surefire and JaCoCo results of Step 3 (filled in by Pair 3) |
