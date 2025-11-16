# Getting Started

This guide shows how to integrate OmniWorks into a host project and perform
your **first brokered tick**.

It assumes you are familiar with C# and basic game loop concepts.

---

## 1. Add OmniWorks.Core

Include the `OmniWorks.Core` project or assembly in your solution.

You should have access to:

- `IOmniResourceBroker`, `OmniResourceBroker`
- `IOmniResourceConverter`, `OmniResourceConverter`
- `IOmniResourceConverterContext`
- `ConsumerReport`, `ProducerReport`, `ConversionResults`
- `ConverterReportRegistry`

---

## 2. Create a Converter Context

Create a class in your host project that implements `IOmniResourceConverterContext`.

```csharp
using OmniWorks.Core;

public sealed class MyConverterContext : IOmniResourceConverterContext
{
    public Guid ConverterId { get; } = Guid.NewGuid();

    // Store last results for debugging or UI
    public ConversionResults LastResults { get; private set; }

    public void RegisterReports(ConverterReportRegistry registry)
    {
        registry.Clear();

        // Example: consume 1 unit/sec of resource 1001
        registry.ConsumerReports.Add(new ConsumerReport
        {
            EndpointId = ConverterId,
            ResourceId = 1001,
            AmountRequestedPerSec = 1.0,
            IsOptional = false
        });

        // Example: produce 0.5 units/sec of resource 1002
        registry.ProducerReports.Add(new ProducerReport
        {
            EndpointId = ConverterId,
            ResourceId = 1002,
            AmountOfferedPerSec = 0.5
        });
    }

    public void OnConversionResult(ConversionResults results)
    {
        LastResults = results;

        // TODO: apply AmountGrantedPerTick / AmountUsedPerTick to your game resources.
    }
}
```

The `MyConverterContext` class is responsible for mapping between **your game’s data**
and OmniWorks’ reports/results.

---

## 3. Wrap the Context with OmniResourceConverter

Create a host component that holds both the context and an `OmniResourceConverter`.

```csharp
public sealed class MyConverterHost
{
    public MyConverterContext Context { get; }
    public OmniResourceConverter Converter { get; }

    public MyConverterHost(IOmniResourceBroker broker)
    {
        Context = new MyConverterContext();
        Converter = new OmniResourceConverter();

        Converter.Initialize(broker, Context);
        Converter.IsEnabled = true;
    }
}
```

This pattern matches the way the test contexts are used: the host object owns
both the context and the converter, and the broker sees only the converter.

---

## 4. Create and Register the Broker

In your simulation manager, create a broker instance and register converters.

```csharp
public sealed class SimulationManager
{
    private readonly OmniResourceBroker broker = new OmniResourceBroker();
    private readonly List<MyConverterHost> converters = new();

    public SimulationManager()
    {
        // Create some converters
        for (int i = 0; i < 5; i++)
        {
            var host = new MyConverterHost(broker);
            converters.Add(host);
            broker.RegisterResourceConverter(host.Converter);
        }
    }

    public void Tick(double deltaTime)
    {
        broker.RunConverters(deltaTime);
    }
}
```

Call `Tick(deltaTime)` once per simulation step (e.g. from your game loop).

---

## 5. Applying Results

The broker does **not** directly modify your game’s resource stores. Instead:

- Each converter’s context receives a `ConversionResults` object.
- You apply the results in whatever way is appropriate for your engine.

From `MyConverterContext.OnConversionResult` you can, for example:

```csharp
public void OnConversionResult(ConversionResults results)
{
    // Example: log granted amounts
    foreach (var consumer in results.BrokeredConsumerReports)
    {
        // consumer.AmountGrantedPerTick tells you how much was granted this tick.
    }

    foreach (var producer in results.BrokeredProducerReports)
    {
        // producer.AmountUsedPerTick tells you how much of the offered amount was used.
    }

    // Handle unbrokered reports (if any) yourself.
}
```

For details on the fields available, see [[Data-Models]].

---

## 6. Next Steps

Once you have a basic integration working:

- Add more converters with different resource IDs and rates.
- Introduce **optional** consumers (`IsOptional = true`).
- Implement **finite capacity** patterns like those in `FiniteCapacityOptionalConsumerContext`.

For richer guidance, see:

- [[Writing-a-Converter]]
- [[Using-the-Broker-in-Game-Code]]
- [[Resource-Broker]]
