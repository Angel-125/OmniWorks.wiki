# Converter Contexts

## Overview

A **converter context** is the glue between OmniWorks and your host environment
(e.g. a KSP part module, a Unity component, or any other simulation system).

The context:

- Knows how to read and write actual game resources.
- Knows which resource IDs correspond to which in‑game resources.
- Exposes those needs and capabilities to OmniWorks via **reports**.

The key interface is `IOmniResourceConverterContext` in `IOmniResourceConverterContext.cs`.

---

## IOmniResourceConverterContext

```csharp
public interface IOmniResourceConverterContext
{
    /// <summary>
    /// Requests that the context host register its desired consumer and
    /// producer reports with the supplied registry.
    /// </summary>
    void RegisterReports(ConverterReportRegistry registry);

    /// <summary>
    /// Called when the converter informs its context host that it has results
    /// of the resource conversions.
    /// </summary>
    void OnConversionResult(ConversionResults results);
}
```

### Responsibilities

- **RegisterReports**
  - The host prepares all of the **ConsumerReport** and **ProducerReport** instances
    for this converter and adds them to the provided `ConverterReportRegistry`.
  - The registry then feeds into the broker’s internal data model.
- **OnConversionResult**
  - Called once per tick (when the broker has computed allocations).
  - The host reads `ConversionResults` and applies them to the real game state.

In other words, the context is where you bridge between:

> *“OmniWorks math”* ⇄ *“actual in‑game resources”*

---

## ConverterReportRegistry

Defined in `ConverterReportRegistry.cs`:

```csharp
public sealed class ConverterReportRegistry
{
    internal readonly List<ConsumerReport> consumerReports = new();
    internal readonly List<ProducerReport> producerReports = new();

    /// <summary>
    /// Gets the list of consumer reports to register.
    /// The caller can add or remove items from this list.
    /// </summary>
    public IList<ConsumerReport> ConsumerReports => consumerReports;

    /// <summary>
    /// Gets the list of producer reports to register.
    /// The caller can add or remove items from this list.
    /// </summary>
    public IList<ProducerReport> ProducerReports => producerReports;

    /// <summary>
    /// Clears the registry.
    /// </summary>
    public void Clear()
    {
        consumerReports.Clear();
        producerReports.Clear();
    }
}
```

**Typical usage pattern inside a context:**

1. The converter calls into the context with a fresh `ConverterReportRegistry`.
2. The context:
   - Optionally calls `registry.Clear()`.
   - Adds `ConsumerReport` and `ProducerReport` instances to the registry lists.
3. The broker enumerates these lists when building its ledger.

---

## Test Contexts

The OmniWorks test project includes several **synthetic converter contexts** that demonstrate
how a real context should behave. These are safe templates for your own adapters.

### MultiResourceConverterContext

Located in `MultiResourceConverterContext.cs`.

Purpose:

- Simulate converters that:
  - Consume many resources (fan‑in).
  - Produce many resources (fan‑out).
- Generate repeatable performance scenarios without external dependencies.

Key behavior:

- Takes lists of `inputResourceIds` and `outputResourceIds`.
- During `RegisterReports`, it:
  - Adds a `ConsumerReport` for each input ID with `AmountRequestedPerSec` set to a configured value.
  - Adds a `ProducerReport` for each output ID with `AmountOfferedPerSec` set to a configured value.
- Stores the last `ConversionResults` it received in `LastResults` via `OnConversionResult`.

This context exercises the broker’s ability to handle **high fan‑in/fan‑out** scenarios.

---

### DualResourceProducerContext

Located in `DualResourceProducerContext.cs`.

Purpose:

- Model a converter that produces **two different resources** simultaneously.
- Used in tests that verify producer behavior and isolation logic.

Behavior highlights:

- Registers two `ProducerReport`s, each with its own `ResourceId`.
- Reads `ConversionResults.BrokeredProducerReports` to verify that both resources were
  handled correctly by the broker.

---

### TestConverterContext

Located in `TestConverterContext.cs`.

Purpose:

- Lightweight, general‑purpose context used in many correctness tests.

Behavior:

- Registers a configurable set of consumer and producer reports.
- Records the last `ConversionResults` object so tests can assert:
  - Correct `IsBrokered` flags.
  - Correct `AmountGrantedPerTick` / `AmountUsedPerTick` values.

---

### FiniteCapacityOptionalConsumerContext

Located in `FiniteCapacityOptionalConsumerContext.cs`.

Purpose:

- Provide **optional** consumers that have a **finite capacity per tick**.
- Used by tests that validate the broker’s handling of:
  - Required vs optional consumption.
  - Partial satisfaction when there is insufficient production.
  - Many converters with optional capacity competing for a shared resource.

Behavior:

- Registers one or more `ConsumerReport` instances with:
  - `IsOptional = true`
  - A fixed `AmountRequestedPerSec`
- During `OnConversionResult`, records how much was actually granted this tick.

These contexts demonstrate how different topologies can be constructed *just by changing the reports*,
without touching the broker implementation.

---

## Writing Your Own Context

To integrate OmniWorks into a real game system:

1. Create a class that implements `IOmniResourceConverterContext`.
2. Store any required references (e.g. part, resource system, configuration).
3. Implement `RegisterReports(ConverterReportRegistry registry)`:
   - Compute how much you want to **request** or **offer** this tick.
   - Map your engine’s resource IDs to `int ResourceId` values.
   - Add `ConsumerReport` / `ProducerReport` objects.
4. Implement `OnConversionResult(ConversionResults results)`:
   - Apply the brokered results to real resources.
   - Handle any `IsBrokered == false` reports yourself.

For a step‑by‑step integration walkthrough, see [[Using-the-Broker-in-Game-Code]] and
[[Writing-a-Converter]].
