# Public Interfaces

This page lists the primary public interfaces exposed by OmniWorks.Core and
summarizes their roles. For deeper discussion, see the linked pages.

---

## IOmniResourceBroker

Defined in `IOmniResourceBroker.cs`. See [[Resource-Broker]] for details.

```csharp
public interface IOmniResourceBroker
{
    bool NeedsRefresh { get; set; }

    bool RegisterResourceConverter(IOmniResourceConverter converter);

    void UnregisterConverter(IOmniResourceConverter converter);
    void UnregisterConverter(Guid converterId);

    void BuildTotals(double deltaTime);
}
```

The concrete implementation, `OmniResourceBroker`, also exposes:

```csharp
public void RunConverters(double deltaTime);
```

---

## IOmniResourceConverter

Defined in `IOmniResourceConverter.cs`. See [[Converter-Model]].

```csharp
public interface IOmniResourceConverter
{
    Guid ConverterId { get; }

    bool IsEnabled { get; set; }
    bool NeedsRefresh { get; set; }

    void Initialize(IOmniResourceBroker broker, IOmniResourceConverterContext context);

    void RegisterReports(List<ConsumerReport> consumerReports,
                         List<ProducerReport> producerReports);

    void OnBrokerResult(double deltaTime);
}
```

`OmniResourceConverter` is the default implementation used by most host code.

---

## IOmniResourceConverterContext

Defined in `IOmniResourceConverterContext.cs`. See [[Converter-Contexts]].

```csharp
public interface IOmniResourceConverterContext
{
    void RegisterReports(ConverterReportRegistry registry);
    void OnConversionResult(ConversionResults results);
}
```

This interface is implemented in host projects that bridge OmniWorks to a specific resource system.

---

## Data Model Types

See [[Data-Models]] for full details.

### ConversionResults

Defined in `ConversionResults.cs`.

- Holds all brokered and unbrokered reports for a single converter in a tick.
- Exposes read‑only lists for consumers and producers.

Key properties (logical view):

- `IReadOnlyList<ConsumerReport> BrokeredConsumerReports`
- `IReadOnlyList<ProducerReport> BrokeredProducerReports`
- `IReadOnlyList<ConsumerReport> UnbrokeredConsumerReports`
- `IReadOnlyList<ProducerReport> UnbrokeredProducerReports`

### ConverterReportRegistry

Defined in `ConverterReportRegistry.cs`.

- Used by contexts to register input/output reports for a converter.

Properties:

- `IList<ConsumerReport> ConsumerReports`
- `IList<ProducerReport> ProducerReports`

### ConsumerReport

Defined in `ConsumerReport.cs`.

- Describes a unit of resource requested by a consumer during this simulation tick.

Fields (simplified):

- `Guid EndpointId`
- `int ResourceId`
- `double AmountRequestedPerSec`
- `bool IsOptional`
- `double AmountGrantedPerTick`
- `bool IsBrokered`

### ProducerReport

Defined in `ProducerReport.cs`.

- Describes a unit of resource offered by a producer.

Fields (simplified):

- `Guid EndpointId`
- `int ResourceId`
- `double AmountOfferedPerSec`
- `double AmountUsedPerTick`
- `bool IsBrokered`

---

## Helper Types

### OmniResourceBroker

Defined in `OmniResourceBroker.cs`.

- Concrete implementation of `IOmniResourceBroker`.
- Maintains internal dictionaries and totals.
- Provides `RunConverters(double deltaTime)` as the main entry point.

See [[Resource-Broker]] and [[Ledger-Refresh-System]] for details.

### OmniResourceConverter

Defined in `OmniResourceConverter.cs`.

- Default implementation of `IOmniResourceConverter`.
- Manages a `ConversionResults` instance per converter.
- Coordinates with an `IOmniResourceConverterContext` host.

See [[Converter-Model]] and [[Converter-Contexts]].
