# Performance Overview

## Goals

The OmniWorks broker was designed with explicit performance goals, validated
by the **OmniResourceBrokerPerformanceTests** suite:

1. **Microsecond-scale per tick** for typical bases.
2. **Near-linear scaling** with converter count.
3. **Predictable behavior** even under:
   - High fan‑in/fan‑out.
   - Many distinct resources.
   - Frequent ledger refreshes under converter churn.
4. **Clear performance budgets**, enforced via unit tests.

The performance tests are located in `OmniResourceBrokerPerformanceTests.cs`
and use a reusable helper `PerfTestLog` in `PerfTestLog.cs`.

---

## PerfTestLog Helper

`PerfTestLog` conditionally logs performance metrics only when the symbol
`OMNIWORKS_PERF_LOG` is defined for the test project.

```csharp
[Conditional("OMNIWORKS_PERF_LOG")]
public static void Report(string testName, double averageMillisecondsPerTick)
{
    string message =
        $"[Perf] {testName}: average = {averageMillisecondsPerTick:F4} ms/tick";

    Console.WriteLine(message);
    Debug.WriteLine(message);
}
```

This allows you to:

- Run tests normally without noise.
- Turn on logging when you want to capture and compare metrics.

---

## Measurement Methodology

All performance tests follow the same general pattern:

1. **Arrange**:
   - Create an `OmniResourceBroker` instance.
   - Create a number of synthetic converter contexts (e.g. `MultiResourceConverterContext`).
   - Register all converters with the broker.

2. **Warmup phase**:
   - Run `RunConverters(deltaTime = 1.0)` for 100 ticks.
   - Stabilizes JIT, caches, and object reuse.

3. **Measurement phase**:
   - Measure multiple calls to `RunConverters(deltaTime = 1.0)` over 10,000 ticks.
   - Compute `averageMillisecondsPerTick` from the elapsed time.

4. **Log (optional)**:
   - Call `PerfTestLog.Report(testName, averageMillisecondsPerTick)`.

5. **Assert**:
   - Verify `averageMillisecondsPerTick < maxAverageMillisecondsPerTick`.
   - The `maxAverageMillisecondsPerTick` constant acts as the **budget** for that scenario.

This exact structure is repeated across all 12 tests, so regression in one
scenario is easy to identify.

---

## Scenarios Covered

The performance suite currently includes (see [[Performance-Test-Suite]] for details):

1. Baseline broker tick cost with synthetic “average” converters.
2. Reference Pathfinder base (5 Haciendas, 4 Casas).
3. Reference base with **maximum fan‑in/fan‑out** per converter.
4. Reference base with **slowest‑throughput** converters.
5. Worst‑case per‑converter enumeration cost (64 inputs / 64 outputs).
6. Broker scaling with converter count (10 → 100 → 1000).
7. Worst‑case ledger refresh under high converter churn.
8. Many distinct resources with large converter count (e.g. 2000 resource IDs).
9. Mixed required and optional consumers under load.
10. Finite‑capacity optional consumers at scale.
11. All producers, no consumers (producer‑only workload).
12. All consumers, no producers (consumer‑only workload).

Each test is documented with a **PURPOSE** and a **PERFORMANCE BUDGET** in the
XML comments above the test method.

---

## Summary of Budgets

The budgets (from comments and code) are:

- **Test 1 – Baseline**:          `maxAverageMillisecondsPerTick = 0.05`
- **Test 2 – Reference base**:    `0.03`
- **Test 3 – Max fan‑in/out**:    `0.04`
- **Test 4 – Slowest throughput**:`0.03`
- **Test 5 – 64 in/out**:         `0.05`
- **Test 6 – Scaling**:           budget derived from observed times (linear scaling enforced).
- **Test 7 – Ledger refresh**:    `0.20`
- **Test 8 – Many resources**:    `0.10`
- **Test 9 – Mixed consumers**:   `0.08`
- **Test 10 – Finite optional**:  `0.08`
- **Test 11 – Producers only**:   `0.08`
- **Test 12 – Consumers only**:   `0.08`

You can adjust these budgets as needed for different hardware, but they are
currently chosen to be generous (~10× the observed times during development)
while still catching regressions.

For a scenario‑by‑scenario breakdown, see [[Performance-Test-Suite]] and
[[Performance-Results]].
