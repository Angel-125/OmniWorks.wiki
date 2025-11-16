# Using the Broker in Game Code

This page ties together the pieces and shows how to use the broker inside a
typical game or simulation loop.

---

## High-Level Flow

At a high level, your game code should:

1. Create a single **OmniResourceBroker** for the simulation scope (e.g. per vessel).
2. Create converters (host + context + `OmniResourceConverter`).
3. Register converters with the broker.
4. Once per simulation tick, call:
   ```csharp
   broker.RunConverters(deltaTime);
   ```
5. Let contexts apply `ConversionResults` to your resource system.

---

## Example: Vessel-Level Manager

```csharp
public sealed class VesselResourceManager
{
    private readonly OmniResourceBroker broker = new OmniResourceBroker();
    private readonly List<MyConverterHost> converterHosts = new();

    public VesselResourceManager(IEnumerable<Part> parts)
    {
        // Pseudocode: discover parts with converters
        foreach (var part in parts)
        {
            // e.g. if (part.HasModule<RefineryModule>())
            var host = new MyConverterHost(broker);
            converterHosts.Add(host);
            broker.RegisterResourceConverter(host.Converter);
        }
    }

    public void Tick(double deltaTime)
    {
        broker.RunConverters(deltaTime);

        // At this point, each host's context has a fresh ConversionResults
        // from which it can update resources and UI.
    }

    public void OnPartRemoved(MyConverterHost host)
    {
        broker.UnregisterConverter(host.Converter);
        converterHosts.Remove(host);
    }
}
```

This pattern mirrors the usage in the performance tests, where many synthetic
converters are created, registered, and driven via `RunConverters`.

---

## Handling Resource Stores

OmniWorks itself does not manipulate your resource stores. Instead:

- `ConversionResults` tells you **how much** each converter should consume/produce.
- Your context uses those values to update the underlying resource system.

Typical logic (pseudocode inside `OnConversionResult`):

```csharp
foreach (var consumer in results.BrokeredConsumerReports)
{
    // Convert AmountGrantedPerTick into a change in your resource store.
    double delta = consumer.AmountGrantedPerTick;
    ResourceStore.Remove(consumer.ResourceId, delta);
}

foreach (var producer in results.BrokeredProducerReports)
{
    double delta = producer.AmountUsedPerTick;
    ResourceStore.Add(producer.ResourceId, delta);
}
```

You can also:

- Clamp changes based on storage capacity.
- Handle unbrokered reports separately (`IsBrokered == false`).

---

## Optional and Finite-Capacity Consumers

Optional consumers (`IsOptional = true`) are satisfied **after** required consumers.

The broker guarantees:

1. Required consumption is computed and satisfied according to available production.
2. Remaining surplus is allocated to optional consumers, possibly only partially.

If you want finite capacity per tick, your context can:

- Use patterns similar to `FiniteCapacityOptionalConsumerContext`.
- Treat `AmountRequestedPerSec` as a per‑tick cap (converted using `deltaTime`).

The performance tests show that many optional consumers can be handled at scale
without performance issues.

---

## Managing Dynamic Converters

Converters may come and go at runtime (e.g. parts added/removed, modules enabled/disabled).

- When a converter is added:
  ```csharp
  broker.RegisterResourceConverter(converter);
  ```
- When a converter is removed:
  ```csharp
  broker.UnregisterConverter(converter);
  ```
- When a converter’s resource set changes:
  ```csharp
  converter.NeedsRefresh = true;
  ```

The broker’s [[Ledger-Refresh-System]] takes care of rebuilding internal mappings
on the next `RunConverters` call.

---

## Multiple Brokers

You may choose to have:

- **One broker per vessel/base** – common for modular simulations.
- **One global broker** – if all converters share a single resource pool.

Each broker is completely self‑contained; just ensure that:

- Each converter is registered with exactly one broker.
- Resource IDs are consistent within that broker’s domain.

---

## Debugging and Profiling

Tips based on the test project:

- Enable `OMNIWORKS_PERF_LOG` in the test project to capture performance metrics.
- Use the patterns in `OmniResourceBrokerIntegrationTests.cs` to verify correctness
  for new converter types.
- Use the performance tests as templates if you suspect a regression in a specific scenario.

For an overview of the provided tests, see:

- [[Performance-Overview]]
- [[Performance-Test-Suite]]
- [[Performance-Results]]
