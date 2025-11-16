# Performance Test Suite

This page describes each performance test in `OmniResourceBrokerPerformanceTests.cs`,
summarizing the intent of the XML comments and how the scenario is constructed.

All tests follow the **measurement methodology** described in [[Performance-Overview]].

---

## Test 1 – Baseline Broker Tick Cost with Synthetic “Average” Converters

**Test name:** `Broker_Performance_BaselineSyntheticAverageConverters_IsUnderBudget`

### Purpose

Measure the average cost of a single broker tick when all converters have
“average” behavior: modest fan‑in/fan‑out and steady throughput, representative
of typical Pathfinder/OmniWorks converter data.

### Scenario

- Create a set of synthetic converters using `MultiResourceConverterContext`.
- Each converter has a small, fixed number of input and output resources.
- All converters are registered with the broker.

### Budget

- `maxAverageMillisecondsPerTick = 0.05`

This budget is roughly 10× the observed baseline on the development machine.

---

## Test 2 – Reference Pathfinder Base (5 Haciendas, 4 Casas)

**Test name:** `Broker_Performance_PathfinderReferenceBase_IsUnderBudget`

### Purpose

Validate performance using a **realistic reference layout**:

- 5 Hacienda parts
- 4 Casa parts
- Each with representative converter counts, for a total of 38 converters.

### Scenario

- Creates synthetic converter contexts mirroring the counts above.
- Connects them through shared resources, similar to a real Pathfinder base.

### Budget

- `maxAverageMillisecondsPerTick = 0.03`

This test ensures that a “normal” modded base is well within budget.

---

## Test 3 – Reference Base with Max Fan‑In/Fan‑Out Converters

**Test name:** `Broker_Performance_PathfinderReferenceBase_MaxFanInFanOut_IsUnderBudget`

### Purpose

Stress the broker’s per‑converter enumeration by constructing converters that:

- Consume many different resources (fan‑in).
- Produce many different resources (fan‑out).

All within the reference Pathfinder base topology.

### Scenario

- Same 5 Haciendas + 4 Casas layout (38 converters total).
- Converters are configured to touch the maximum number of input and output
  resources seen in real data.

### Budget

- `maxAverageMillisecondsPerTick = 0.04`

---

## Test 4 – Reference Base with Slowest‑Throughput Converters

**Test name:** `Broker_Performance_PathfinderReferenceBase_SlowestThroughput_IsUnderBudget`

### Purpose

Emulate converters with the **slowest overall throughput** observed in real
Pathfinder data, to ensure that low flow rates do not trigger pathological
behavior.

### Scenario

- Again uses the 5 Haciendas + 4 Casas reference layout.
- Configures converters with very small per‑second rates, driving scenarios
  where consumers’ requests may only be partially satisfied.

### Budget

- `maxAverageMillisecondsPerTick = 0.03`

---

## Test 5 – Worst‑Case Per‑Converter Enumeration Cost (64 In / 64 Out)

**Test name:** `Broker_Performance_WorstCaseConverterEnumeration_IsUnderBudget`

### Purpose

Stress the broker’s inner loops with converters that:

- Consume up to **64 different resources**.
- Produce up to **64 different resources**.

This is a deliberately exaggerated “worst‑case” designed to validate scalability
and guard against O(N²) behavior.

### Scenario

- Builds a small number of converters, each with 64 inputs and 64 outputs,
  using `MultiResourceConverterContext`.
- All share a common broker instance.

### Budget

- `maxAverageMillisecondsPerTick = 0.05`

---

## Test 6 – Broker Scaling with Converter Count (10 → 100 → 1000)

**Test name:** `Broker_Performance_ScalingWithConverterCount_IsUnderBudget`

### Purpose

Demonstrate that the broker’s cost scales **approximately linearly** with
converter count:

- 10 converters
- 100 converters
- 1000 converters

### Scenario

- Creates three groups of converters using the same basic pattern.
- Runs separate timing loops and compares results.

### Budget

The test uses a relational assertion rather than a fixed budget:

- Ensures that the 100‑converter case is ~10× the 10‑converter case.
- Ensures that the 1000‑converter case is ~10× the 100‑converter case,
  within a safety margin.

This enforces **linear scaling**.

---

## Test 7 – Worst‑Case Ledger Refresh Under High Converter Churn

**Test name:** `Broker_Performance_WorstCaseLedgerRefreshUnderChurn_IsUnderBudget`

### Purpose

Exercise the **ledger refresh system** in its worst form:

- The broker is forced to rebuild its ledger on **every tick**.
- Converters are added/removed or marked as needing refresh repeatedly.

### Scenario

- Each `RunConverters` call triggers a full ledger rebuild.
- The test ensures that even this degenerate pattern remains bounded.

### Budget

- `maxAverageMillisecondsPerTick = 0.20`

---

## Test 8 – Many Distinct Resources with Large Converter Count

**Test name:** `Broker_Performance_ManyDistinctResources_IsUnderBudget`

### Purpose

Stress test the broker’s dictionaries and per‑resource loops by:

- Using **hundreds to thousands of distinct resource IDs**.
- Attaching those resources to many converters.

### Scenario

- Configures converters so that almost every converter has its own set of IDs.
- Ensures the broker’s aggregation across many dictionary keys is efficient.

### Budget

- `maxAverageMillisecondsPerTick = 0.10`

---

## Test 9 – Mixed Required and Optional Consumers Under Load

**Test name:** `Broker_Performance_MixedRequiredAndOptionalConsumers_UnderLoad_IsUnderBudget`

### Purpose

Validate performance when the broker must:

- Satisfy **required** consumers first.
- Then apply remaining surplus to **optional** consumers.
- All at scale (many converters sharing a resource).

### Scenario

- A shared production resource with both required and optional consumers.
- Guards against hidden O(N²) behavior in the allocation logic.

### Budget

- `maxAverageMillisecondsPerTick = 0.08`

---

## Test 10 – Finite‑Capacity Optional Consumers at Scale

**Test name:** `Broker_Performance_FiniteCapacityOptionalConsumers_IsUnderBudget`

### Purpose

Model systems where optional consumers:

- Have a **fixed maximum rate** per tick.
- Compete for a shared resource with limited production.

### Scenario

- Uses `FiniteCapacityOptionalConsumerContext` to configure many optional
  consumers with finite capacity.
- Ensures that partial fills and optional allocation remain efficient.

### Budget

- `maxAverageMillisecondsPerTick = 0.08`

---

## Test 11 – All Producers, No Consumers (Producer‑Only Workload)

**Test name:** `Broker_Performance_AllProducers_NoConsumers_IsUnderBudget`

### Purpose

Verify that producer‑only scenarios are handled efficiently and do not require
unnecessary work in the allocation stage.

### Scenario

- 1000 converters, all **producers** of a shared resource.
- No consumers.

### Budget

- `maxAverageMillisecondsPerTick = 0.08`

---

## Test 12 – All Consumers, No Producers (Consumer‑Only Workload)

**Test name:** `Broker_Performance_AllConsumers_NoProducers_IsUnderBudget`

### Purpose

The converse of Test 11: validate consumer‑only workloads.

### Scenario

- 1000 converters, all **consumers** of a shared resource.
- No producers.

### Budget

- `maxAverageMillisecondsPerTick = 0.08`

---

For a high‑level summary table of observed vs budgeted results, see [[Performance-Results]].
