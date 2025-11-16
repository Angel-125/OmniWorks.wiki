# Resource Broker

## Overview

The **OmniResourceBroker** is the heart of OmniWorks. It performs a *net‑metered* pass over all
registered converters, then tells each converter how much it may actually consume and produce
during a simulation tick.

Instead of every converter fighting over the same resource store in an arbitrary order, the broker:

1. Collects **ConsumerReport** and **ProducerReport** data from each converter.
2. Aggregates totals for each resource ID.
3. Computes how much demand can actually be satisfied.
4. Allocates per‑converter **ConversionResults**.
5. Marks some reports as **brokered** and others as **unbrokered** (to be handled by the host).

This design guarantees **order‑independent**, **deterministic** behavior and makes complex
converter networks tractable and fast, even at large scale.

---

## Responsibilities

The broker is responsible for:

- Tracking which converters touch which resources.
- Maintaining per‑resource totals:
  - `totalProducedByResourceId`
  - `totalRequiredConsumedByResourceId`
  - `totalOptionalConsumedByResourceId`
- Determining which resources are worth brokering and which are **isolated**.
- Marking **brokered** vs **unbrokered** reports:
  - Brokered → the broker will compute and assign usage/amounts.
  - Unbrokered → the converter’s host must handle the resource manually.
- Driving one full *broker cycle* per simulation tick via `RunConverters(deltaTime)`.

Internally, the concrete implementation is `OmniResourceBroker : IOmniResourceBroker` in
`OmniResourceBroker.cs`.

---

## Core Concepts

### Resource IDs

- Resources are identified by an `int` **ResourceId** (for example, a KSP `PartResourceDefinition.Id`).
- The broker does not care what the IDs *mean* – that is the host’s concern.
- The set of all resource IDs seen in a tick is tracked in `knownResourceIds`.

### Endpoint IDs (Converter IDs)

- Each converter is identified by a `Guid` **EndpointId**.
- This Guid is stored in each **ConsumerReport** and **ProducerReport** so the broker
  can map reports back to the owning converter.

### Reports

Two types of reports exist:

- **ProducerReport**
  - Fields (public):
    - `Guid EndpointId`
    - `int ResourceId`
    - `double AmountOfferedPerSec`
    - `double AmountUsedPerTick` (set by the broker)
    - `bool IsBrokered` (set by the broker)
- **ConsumerReport**
  - Fields (public):
    - `Guid EndpointId`
    - `int ResourceId`
    - `double AmountRequestedPerSec`
    - `bool IsOptional`
    - `double AmountGrantedPerTick` (set by the broker)
    - `bool IsBrokered` (set by the broker)

These reports are grouped into a **ConverterReportRegistry** and later surfaced back to the host
as a **ConversionResults** instance.

For details, see:

- [[Data-Models]]
- [[Converter-Contexts]]

---

## Public Interface

The broker is defined by `IOmniResourceBroker`:

```csharp
public interface IOmniResourceBroker
{
    /// <summary>
    /// Flag to indicate that the resource broker's data models are in need of a refresh.
    /// </summary>
    bool NeedsRefresh { get; set; }

    /// <summary>
    /// Registers a resource converter with the broker.
    /// </summary>
    bool RegisterResourceConverter(IOmniResourceConverter converter);

    /// <summary>
    /// Unregisters a resource converter from the broker.
    /// </summary>
    void UnregisterConverter(IOmniResourceConverter converter);

    /// <summary>
    /// Unregisters a resource converter from the broker.
    /// </summary>
    void UnregisterConverter(Guid converterId);

    /// <summary>
    /// Builds the internal ledger with all the totals for resources consumed and produced.
    /// </summary>
    void BuildTotals(double deltaTime);
}
```

The concrete broker also exposes:

```csharp
public void RunConverters(double deltaTime);
```

which is the primary entry point used by tests and by host code: call this **once per simulation tick**.

---

## Lifecycle and Algorithm

### 1. Registration

Converters (typically `OmniResourceConverter` instances) are registered via:

```csharp
broker.RegisterResourceConverter(converter);
```

The broker records:

- The converter’s Guid (`EndpointId`).
- Which resource IDs that converter touches (via gathered reports).
- Internal mappings such as `convertersByResourceId[resourceId]`.

### 2. Marking the ledger dirty

Whenever converters are added/removed, or the set of resource IDs they touch changes, the broker sets:

```csharp
NeedsRefresh = true;
```

This is a hint that any cached lookups/graphs should be rebuilt before the next tick.

### 3. Per-tick execution with `RunConverters`

Each simulation tick, host code calls:

```csharp
broker.RunConverters(deltaTime);
```

Internally this does (simplified):

1. **Refresh ledger if needed**
   - If `NeedsRefresh` is true, rebuild resource/endpoint relationships.
   - Cull **isolated resources** (see below).
2. **Build totals**
   - Call each converter’s `RegisterReports(...)` via the internal aggregation path.
   - Populate `producerReportsByResourceId` and `consumerReportsByResourceId`.
   - Accumulate:
     - `totalProducedByResourceId`
     - `totalRequiredConsumedByResourceId`
     - `totalOptionalConsumedByResourceId`
3. **Allocate resources**
   - For each `resourceId` in `knownResourceIds`:
     - Compute satisfaction ratios for required consumers.
     - Optionally satisfy optional consumers with remaining surplus.
     - Set `AmountGrantedPerTick` and `AmountUsedPerTick` accordingly.
4. **Dispatch results**
   - Build a `ConversionResults` object for each converter:
     - Contains that converter’s brokered and unbrokered reports.
   - Call `OnConversionResult(results)` on each `IOmniResourceConverterContext`.

### 4. BuildTotals only

You may call `BuildTotals(deltaTime)` directly if you need to manage the final
application of results yourself. The tests and default pattern, however, rely
on `RunConverters(deltaTime)`, which wraps the full cycle.

---

## Isolated Resources and `IsBrokered`

A **resource** is considered *isolated* if, for that resource ID:

- There is no producer, or
- There is no consumer.

Earlier test iterations used a stricter rule (e.g., requiring 2+ converters to touch a resource);
the current behavior is based on a simpler invariant:

> **A resource is only worth brokering if it has at least one producer and at least one consumer.**

For isolated resources:

- Their reports are **removed from the internal broker ledger**.
- The broker sets `IsBrokered = false` on the affected reports.
- The owning converter will see them in `ConversionResults.UnbrokeredConsumerReports` or
  `ConversionResults.UnbrokeredProducerReports` and must handle them itself.

This behavior is validated in the integration tests and ensures that:

- The broker never wastes time handling one‑sided resources.
- Host code retains full control over “local only” resource flows.

---

## Determinism and Ordering

Key design points that show up in the tests:

- The broker does **not** depend on converter registration order.
- All allocations are computed from **aggregated totals**, not per‑converter mutation order.
- Optional consumers are satisfied **after** required consumers, using whatever surplus remains.

This allows you to:

- Add or remove converters at runtime.
- Change the topology of the resource graph.
- Run large bases (hundreds of converters) without worrying about update order.

For further details on performance characteristics, see:

- [[Performance-Overview]]
- [[Performance-Test-Suite]]
- [[Performance-Results]]
