# Data Models

This page documents the core data model types used by the broker and
converters: `ConsumerReport`, `ProducerReport`, `ConversionResults`,
and `ConverterReportRegistry`.

The descriptions here are derived from the comments in the corresponding
`.cs` files.

---

## ConsumerReport

Defined in `ConsumerReport.cs`.

> “Describes a unit of resource requested by a consumer during this simulation tick.”

Fields (public):

- `Guid EndpointId`
  - The converter that owns this report.
- `int ResourceId`
  - The ID of the resource to consume.
- `double AmountRequestedPerSec`
  - How much the consumer would like to receive, expressed as *units per second*.
- `bool IsOptional`
  - `false` → required consumer (must be satisfied as much as possible).
  - `true` → optional consumer (only satisfied after required consumers).
- `double AmountGrantedPerTick`
  - How much the broker actually granted **for this tick** (already multiplied by `deltaTime`).
  - Managed by the broker.
- `bool IsBrokered`
  - `true` → handled via the broker’s net‑metering logic.
  - `false` → the broker has deemed this report unbrokered (e.g. isolated resource);
    the host must handle it manually.
  - Managed by the broker.

---

## ProducerReport

Defined in `ProducerReport.cs`.

> “Describes a unit of resource offered by a producer.”

Fields (public):

- `Guid EndpointId`
  - The converter that owns this report.
- `int ResourceId`
  - The resource being produced.
- `double AmountOfferedPerSec`
  - The *maximum* amount the converter is willing/able to produce this tick,
    expressed as units per second.
- `double AmountUsedPerTick`
  - How much of the offered amount the broker actually used **for this tick**
    (already multiplied by `deltaTime`).
  - Managed by the broker.
- `bool IsBrokered`
  - `true` → this producer participates in brokered flows.
  - `false` → the broker has excluded this report (e.g. isolated resource);
    the host should handle it manually.
  - Managed by the broker.

---

## ConversionResults

Defined in `ConversionResults.cs`.

> “Represents the results of brokered and non‑brokered consumers and producers
> that a Resource Converter provides to its clients. This report is specific to
> the resources managed by the converter.”

Internally, `ConversionResults` is reused by `OmniResourceConverter` to avoid
allocating new lists each tick. It maintains four collections:

- Brokered consumer reports.
- Brokered producer reports.
- Unbrokered consumer reports.
- Unbrokered producer reports.

Logical API (simplified):

```csharp
public sealed class ConversionResults
{
    public IReadOnlyList<ConsumerReport> BrokeredConsumerReports { get; }
    public IReadOnlyList<ProducerReport> BrokeredProducerReports { get; }
    public IReadOnlyList<ConsumerReport> UnbrokeredConsumerReports { get; }
    public IReadOnlyList<ProducerReport> UnbrokeredProducerReports { get; }

    internal void Clear() { ... }
}
```

All lists are **per converter per tick**. A context receives the `ConversionResults`
for its own converter in `IOmniResourceConverterContext.OnConversionResult(...)`.

---

## ConverterReportRegistry

Defined in `ConverterReportRegistry.cs`.

> “Represents a registry of consumer and producer reports. Used when a host of
> a converter registers its resource reports.”

Internally stores two mutable lists:

- `List<ConsumerReport> consumerReports`
- `List<ProducerReport> producerReports`

Public API:

```csharp
public sealed class ConverterReportRegistry
{
    public IList<ConsumerReport> ConsumerReports => consumerReports;
    public IList<ProducerReport> ProducerReports => producerReports;

    public void Clear()
    {
        consumerReports.Clear();
        producerReports.Clear();
    }
}
```

Usage:

- The `IOmniResourceConverterContext` implementation populates this registry in
  `RegisterReports(ConverterReportRegistry registry)`.
- `OmniResourceConverter` then copies these into the broker’s internal structures.

---

For a description of how these data models participate in the overall flow,
see:

- [[Resource-Broker]]
- [[Converter-Model]]
- [[Converter-Contexts]]
