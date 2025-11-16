# Writing a Converter

This page walks through writing a converter that plugs cleanly into the
OmniWorks broker using the provided `OmniResourceConverter` helper.

---

## Design Pattern

A typical setup looks like this:

- **Host component** (e.g. KSP PartModule, Unity MonoBehaviour):
  - Owns the converter context.
  - Owns an `OmniResourceConverter` instance.
  - Controls `IsEnabled` and any UI/state.
- **Context** (`IOmniResourceConverterContext`):
  - Knows about actual game resources.
  - Implements `RegisterReports` and `OnConversionResult`.
- **Broker** (`OmniResourceBroker`):
  - Lives in a central manager and orchestrates all converters.

---

## Step 1 – Implement the Context

```csharp
public sealed class MyRefineryContext : IOmniResourceConverterContext
{
    public Guid ConverterId { get; } = Guid.NewGuid();

    public ConversionResults LastResults { get; private set; }

    public void RegisterReports(ConverterReportRegistry registry)
    {
        registry.Clear();

        // Example: consume Ore, produce Metal
        registry.ConsumerReports.Add(new ConsumerReport
        {
            EndpointId = ConverterId,
            ResourceId = ResourceIds.Ore,
            AmountRequestedPerSec = 0.5,
            IsOptional = false
        });

        registry.ProducerReports.Add(new ProducerReport
        {
            EndpointId = ConverterId,
            ResourceId = ResourceIds.Metal,
            AmountOfferedPerSec = 0.25
        });
    }

    public void OnConversionResult(ConversionResults results)
    {
        LastResults = results;

        // Apply results to game resources
        // e.g. actually remove Ore and add Metal according to AmountGrantedPerTick / AmountUsedPerTick
    }
}
```

The context is responsible for mapping game‑specific concepts (e.g. “Ore”)
to the integer `ResourceId`s and for translating the broker’s outputs into
changes in your resource system.

---

## Step 2 – Wrap the Context with OmniResourceConverter

```csharp
public sealed class MyRefinery
{
    public MyRefineryContext Context { get; }
    public OmniResourceConverter Converter { get; }

    public MyRefinery(IOmniResourceBroker broker)
    {
        Context = new MyRefineryContext();
        Converter = new OmniResourceConverter();

        Converter.Initialize(broker, Context);
        Converter.IsEnabled = true;
    }
}
```

You now have a converter that the broker can drive.

---

## Step 3 – Register with the Broker

From your simulation manager or vessel manager:

```csharp
var broker = new OmniResourceBroker();
var refinery = new MyRefinery(broker);

broker.RegisterResourceConverter(refinery.Converter);
```

When the refinery is destroyed or unloaded, call:

```csharp
broker.UnregisterConverter(refinery.Converter);
```

This automatically marks the ledger for refresh.

---

## Step 4 – Handling Enable/Disable and Refresh

You can enable or disable the converter at runtime:

```csharp
refinery.Converter.IsEnabled = false; // stops generating reports
```

If your converter changes its structure (e.g. starts using new resources),
set:

```csharp
refinery.Converter.NeedsRefresh = true;
```

The default implementation forwards this to the broker, setting
`IOmniResourceBroker.NeedsRefresh = true` so the ledger is rebuilt on
the next `RunConverters` call.

---

## Step 5 – Interpreting ConversionResults

In `MyRefineryContext.OnConversionResult` you will receive a `ConversionResults`
instance for this converter.

Key collections:

- `BrokeredConsumerReports`
- `BrokeredProducerReports`
- `UnbrokeredConsumerReports`
- `UnbrokeredProducerReports`

For each brokered report:

- **ConsumerReport**
  - `AmountRequestedPerSec` – what you asked for, per second.
  - `AmountGrantedPerTick` – what you actually got this tick.
  - `IsBrokered` – `true`.
- **ProducerReport**
  - `AmountOfferedPerSec` – what you offered, per second.
  - `AmountUsedPerTick` – what the broker actually used this tick.
  - `IsBrokered` – `true`.

Unbrokered reports are ones where the broker determined there was no matching
producer or consumer; it sets `IsBrokered = false`, and you are responsible
for handling them explicitly.

For details on the data structures, see [[Data-Models]].

---

## Step 6 – Testing Your Converter

You can write unit tests similar to those in `OmniResourceBrokerIntegrationTests.cs`:

- Use your real context or a simplified variant.
- Register it with an `OmniResourceBroker` instance.
- Call `RunConverters(deltaTime)`.
- Inspect the context’s `LastResults` to validate behavior.

This mirrors the patterns used by the synthetic test contexts in the OmniWorks test project.
