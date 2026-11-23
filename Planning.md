# Planning

## What we do, and what we do not

- Step 1 "does not have its own assessment": what is graded is the test design (PDF) and its JUnit implementation. So there are **no use cases, analysis or UML design** for this program, only clean code that is easy to test.
- Design decisions where the statement is ambiguous are documented in the README so Pair 2 and Pair 3 can work without guesswork.

## Step 1 tasks (Pair 1)

Parent issue: [#1](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/issues/1) (`Step 1 – Program (Pair 1)`).

| # | Task | What it includes | Owner | Issue |
|---|---|---|---|---|
| T1 | Maven skeleton and CI | `pom.xml` with Java 21, JUnit 6.1.3, Surefire 3.5.6 and JaCoCo 0.8.16; `.gitignore`; empty packages `domain` and `ui`; CI workflow with `mvn -B verify` | Marcos | [#2](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/issues/2) |
| T2 | Domain and parking rules | Input data validated in constructors, exceptions, public business-logic method(s) with named constants and Javadoc, README decisions and "Methods to test" table | Ignacio | [#3](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/issues/3) |
| T3 | Console interface | Command-line interface in `es.uclm.iso2.parking.ui` not coupled to the domain, and how to run it in the README | Marcos | [#4](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/issues/4) |

T1 goes first, because T2 and T3 start from the skeleton on `develop`. Nobody can approve their own pull request, so each pull request is approved by the other member of Pair 1.

## Plan to follow

1. **Step 1 (Pair 1):** Merge T1 (Maven skeleton and CI) into `develop`; then implement T2 (domain) and T3 (console) on `feature/*` branches with pull requests to `develop`.
2. **Deliver Step 1:** Code merged on `develop`; notify Pair 2 so they can start the test design, and close [igrt08-uclm/2026-ISO2-3A1.02#156](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/156).
3. **Step 2 (Pair 2):** Pair 2 designs the test cases and delivers `ISO2-2026-Grupo3A102-Testing-P1.pdf` ([#157](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/157)).
4. **Step 3 (Pair 3):** Pair 3 implements the JUnit tests on a `hotfix/*` branch created from `develop`, sets `haltOnFailure` to `true` in `pom.xml`, achieves ≥ 80 % line coverage with JaCoCo, fills in [[Test reports]] and opens a pull request to `develop` ([#158](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/158)).
5. **Close:** One pull request `develop` → `main`; the coordinator uploads the ZIP with the three PDFs to the Virtual Campus ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)).

## Proposed dates (to reach 15/12/2026)

*Proposal, aligned with P2 and P3.*

| Step | Who | Date |
|---|---|---|
| Skeleton and CI merged into `develop` | Pair 1 | Tue 24/11 |
| Step 1: code merged into `develop` | Pair 1 | Fri 27/11 |
| Step 2: test design PDF | Pair 2 | Fri 04/12 |
| Step 3: JUnit tests, coverage ≥ 80 %, reports in the wiki | Pair 3 | Thu 10/12 |
| Review and fixes | Everybody | Sat 12/12 |
| ZIP uploaded to the Virtual Campus ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)) | Coordinator | Sun 13/12 |

## How we work

- `main` and `develop` are protected: they only change through pull requests approved by someone other than the author, with no deletion or force push.
- `feature/*` and `hotfix/*` are protected against deletion and force push (branches are never deleted, not even after merging).
- Step 1: each task on a `feature/short-description` branch created from `develop`, with a pull request to `develop` that says `Closes #n`.
- GitHub Actions runs `mvn -B verify` on every push and pull request to `main` and `develop`.
- Step 3: Pair 3 works on a `hotfix/*` branch created from `develop`, sets `haltOnFailure` to `true` in `pom.xml`, fills in [[Test reports]], and opens a pull request to `develop`.
