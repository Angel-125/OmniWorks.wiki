# Performance Results

This page summarizes the key performance results captured in the tests and
described in the comments of `OmniResourceBrokerPerformanceTests.cs`.

All measurements follow the shared methodology outlined in [[Performance-Overview]]:

- 100 warmup ticks.
- 10,000 measured ticks.
- `RunConverters(deltaTime = 1.0)` per tick.
- Average milliseconds per tick compared against a budget.

> **Note:** The specific observed times will vary by machine. The budgets are chosen
> to be generous vs. the development hardware, while still catching regressions.

---

## Summary Table

| #  | Scenario                                         | Converters | Notes                                      | Budget (ms/tick) |
|----|--------------------------------------------------|-----------:|--------------------------------------------|------------------:|
| 1  | Baseline synthetic “average” converters          |  ~O(10–50) | Typical fan‑in/fan‑out                     | 0.05             |
| 2  | Pathfinder reference base                        |        38  | 5 Haciendas + 4 Casas                      | 0.03             |
| 3  | Reference base, max fan‑in/fan‑out               |        38  | Worst case per converter I/O               | 0.04             |
| 4  | Reference base, slowest throughput               |        38  | Small per‑second flows                     | 0.03             |
| 5  | Worst‑case 64 in / 64 out per converter          |   small N  | Stress inner loops                          | 0.05             |
| 6  | Scaling test (10/100/1000 converters)            |   10–1000 | Enforces approximate linear scaling        | relational       |
| 7  | Worst‑case ledger refresh every tick             |   O(100+) | Forces rebuild on every `RunConverters`    | 0.20             |
| 8  | Many distinct resources (e.g. 2000 IDs)          |   O(100+) | Stresses dictionary lookups                | 0.10             |
| 9  | Mixed required + optional consumers under load   |   O(100+) | Required first, optional with surplus      | 0.08             |
| 10 | Finite‑capacity optional consumers               |   O(100+) | Optional consumers with capped rates       | 0.08             |
| 11 | Producer‑only workload                           |      1000 | All producers, no consumers                | 0.08             |
| 12 | Consumer‑only workload                           |      1000 | All consumers, no producers                | 0.08             |

All tests are structured to **fail loudly** if the average milliseconds per tick
exceeds the defined budget.

---

## Interpreting the Results

From the test suite:

- Typical bases (e.g. a 38‑converter Pathfinder layout) are **far below** their
  budgets (on the development machine, in the low microseconds per tick).
- Even the intentionally pathological scenarios (64‑in/64‑out, many distinct
  resources, full ledger refresh every tick) stay under their budgets.

The budgets thus represent **safety envelopes**, not peak measurements.

---

## Using These Results in Your Project

You can:

- Keep the existing budgets as‑is and treat them as guardrails.
- Tighten budgets on higher‑end hardware to enforce stricter regressions.
- Add new performance tests for your own specific layouts or edge cases.

To add a new performance test:

1. Follow the pattern from any existing test in `OmniResourceBrokerPerformanceTests.cs`.
2. Construct synthetic converter contexts representing your use‑case.
3. Use the shared helper that:
   - Runs warmup ticks.
   - Runs timed ticks.
   - Logs via `PerfTestLog.Report` (optional).
   - Asserts against a budget.

For the exact implementation of each test, see [[Performance-Test-Suite]].
