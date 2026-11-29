# Test reports

Results of the JUnit tests of Step 3, filled in by **Pair 3** (Denis, Rodrigo, David) from `mvn verify` on the `hotfix` branch. The test cases come from the PDF of Pair 2 (`ISO2-2026-Grupo3A102-Testing-P1.pdf`).

*Why this page:* the statement asks for the testing report results in the wiki of each project.

**Date:** 29/11/2026 · **Branch and commit:** `hotfix/junit-tests`, [`509b33e`](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/commit/509b33e) · **Pull request:** [#15](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/15)

## Surefire (target/surefire-reports)

| Test class | Tests | Failures | Errors | Skipped |
|---|---|---|---|---|
| `ParkingStayTest` | 17 | 0 | 0 | 0 |
| `ParkingFeeCalculatorTest` | 16 | 0 | 0 | 0 |
| `ParkingConsoleTest` | 18 | 0 | 0 | 0 |
| `MainTest` | 1 | 0 | 0 | 0 |
| **Total** | **52** | **0** | **0** | **0** |

## JaCoCo (target/site/jacoco/index.html)

| Class | Lines covered | Branches covered |
|---|---|---|
| `ParkingStay` | 16/16 | 8/8 |
| `ParkingFeeCalculator` | 9/9 | 4/4 |
| `ParkingConsole` | 42/42 | 18/18 |
| `Main` | 2/2 | – |
| **Total** (minimum 80 % of lines) | **69/69 (100 %)** | **30/30 (100 %)** |

![JaCoCo report of Parking](images/jacoco-p1.png)

## Tests by section of the PDF

Each case is one method named after its id (`tc01` … `tc52`). A case can belong to several sections, so the numbers add up to more than 52.

| Section of the PDF | Test class and methods | Number of tests |
|---|---|---|
| 5. Combinatorial | Only the maximum is calculated (70). Both constructors have all their combinations: `ParkingStayTest` tc01–tc06, tc51, tc52 and `ParkingConsoleTest` tc32–tc35 | 12 |
| 6. Each use | tc02–tc04, tc06, tc07, tc12, tc14, tc16–tc33, tc36–tc50 | 40 |
| 7. Pairwise | `ParkingStayTest` tc01–tc15, tc51, tc52 and `ParkingConsoleTest` tc32–tc35 | 21 |
| 8. Decision coverage | tc02, tc04–tc06, tc08, tc13, tc19, tc20, tc22, tc23, tc32, tc35–tc37, tc39, tc41, tc42, tc46–tc49 | 21 |

## Comments

No test failed and no defect was found. All lines and branches are covered.
