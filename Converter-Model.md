# Converter Model

## Overview

Converters are the *clients* of the broker. Every game or simulation “thing” that
consumes and/or produces resources (generators, refineries, fuel cells, drills,
greenhouses, fuel tanks, etc.) is represented as a converter.

OmniWorks separates:

- The **converter logic** (`IOmniResourceConverter` / `OmniResourceConverter`)
- The **context/host implementation** (`IOmniResourceConverterContext`)
- The **broker** (`IOmniResourceBroker`)

This lets you reuse the conversion engine in different host environments (e.g. different games)
while keeping the data model and algorithm consistent.

---

## IOmniResourceConverter

Defined in `IOmniResourceConverter.cs`:

```csharp
public interface IOmniResourceConverter
{
    /// <summary>
    /// Unique identifier for this converter.
    /// </summary>
    Guid ConverterId { get; }

    /// <summary>
    /// Gets or sets whether the converter is currently active.
    /// </summary>
    bool IsEnabled { get; set; }

    /// <summary>
    /// Gets or sets whether the converter needs the broker to refresh its internal data models.
    /// </summary>
    bool NeedsRefresh { get; set; }

    /// <summary>
    /// Called when the broker is initialized. Provides access to the broker and the host context.
    /// </summary>
    void Initialize(IOmniResourceBroker broker, IOmniResourceConverterContext context);

    /// <summary>
    /// Called by the broker to obtain the converter's consumer and producer reports.
    /// </summary>
    void RegisterReports(List<ConsumerReport> consumerReports, List<ProducerReport> producerReports);

    /// <summary>
    /// Called when the broker has completed its net-metered assessments.
    /// </summary>
    void OnBrokerResult(double deltaTime);
}
```

> **Note:** Some XML comments in the source are elided with `...` but the semantic
> contracts above match the intent of the interface and its default implementation.

---

## OmniResourceConverter (Default Implementation)

`OmniResourceConverter` in `OmniResourceConverter.cs` provides a reusable base implementation
of `IOmniResourceConverter`. Most host code should *compose* this class rather than rolling
its own converter implementation.

Key responsibilities:

- Store references to:
  - The `IOmniResourceBroker` instance.
  - The `IOmniResourceConverterContext` host (via a `WeakReference`).
- Coordinate report gathering via a `ConverterReportRegistry`.
- Call into the host context when broker results are available.

### Important members (high‑level)

- `Guid ConverterId` – usually initialized once per host instance.
- `bool IsEnabled` – flipped on and off by the host (e.g. UI toggle).
- `bool NeedsRefresh` – when set `true`, also sets `broker.NeedsRefresh` so the broker knows
  that the overall ledger must be rebuilt.
- `void Initialize(IOmniResourceBroker broker, IOmniResourceConverterContext context)` – links
  the converter to a broker and its host context.
- `void RegisterReports(List<ConsumerReport> consumerReports, List<ProducerReport> producerReports)` –
  forwards to the context using a `ConverterReportRegistry`.
- `void OnBrokerResult(double deltaTime)` – in the default implementation, forwards a prepared
  `ConversionResults` object back to the host context.

Internally, `OmniResourceConverter` maintains a single `ConversionResults` instance per converter
and reuses it across ticks, clearing and repopulating it to minimize allocations.

---

## Converter Responsibilities

A converter is responsible for:

- Describing **what it wants to consume** this tick.
- Describing **what it can produce** this tick.
- Applying the **results** that the broker returns.

Put differently:

> Converters tell the broker “I can offer X, I’d like Y” and the broker responds with
> “Here is what you actually got and used this tick.”

The *host* decides how this translates into game behavior (e.g. changing
resource quantities, animating status lights, etc.).

---

## Typical Converter Flow

For each game tick:

1. The host calls `broker.RunConverters(deltaTime)`.
2. The broker calls `RegisterReports` on each registered converter.
3. The converter:
   - Clears any previous reports in the provided lists.
   - Adds one or more `ConsumerReport` / `ProducerReport` instances describing this tick.
4. The broker aggregates reports, computes allocations, and builds `ConversionResults` for each converter.
5. The broker calls `converter.OnBrokerResult(deltaTime)`.
6. The converter/host reads the `ConversionResults` via the context and updates game state.

For examples of synthetic converters and their behavior, see the test contexts:

- `MultiResourceConverterContext`
- `DualResourceProducerContext`
- `FiniteCapacityOptionalConsumerContext`
- `TestConverterContext`

described on [[Converter-Contexts]].

---

## When to Set `NeedsRefresh`

`NeedsRefresh` should be set to `true` when:

- A converter **starts or stops** using a particular resource ID.
- The converter’s internal topology changes such that its set of reports will change structure.
- The converter is (un)registered with the broker.

The default `OmniResourceConverter` automatically forwards `NeedsRefresh = true` to the broker:

```csharp
if (resourceBroker != null)
    resourceBroker.NeedsRefresh = value;

needsRefresh = value;
```

This ensures that the next `RunConverters` call will rebuild any cached ledger state and correctly
include or exclude this converter’s contributions.

For more details on the ledger and refresh rules, see [[Ledger-Refresh-System]].
