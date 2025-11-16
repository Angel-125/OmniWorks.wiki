# Helper Types

This page documents key helper types in the OmniWorks core and test code
that support the broker and converters.

---

## OmniResourceBroker (Concrete Broker)

Defined in `OmniResourceBroker.cs`.

Implements `IOmniResourceBroker` and provides the actual net‑metered resource
allocation algorithm.

Key responsibilities:

- Maintain internal mappings:
  - `knownResourceIds`
  - `convertersByResourceId`
  - `producerReportsByResourceId`
  - `consumerReportsByResourceId`
- Maintain totals:
  - `totalProducedByResourceId`
  - `totalRequiredConsumedByResourceId`
  - `totalOptionalConsumedByResourceId`
- Cull isolated resources and mark their reports as unbrokered.
- Drive `RunConverters(double deltaTime)` each tick.

See [[Resource-Broker]] and [[Ledger-Refresh-System]].

---

## OmniResourceConverter (Concrete Converter)

Defined in `OmniResourceConverter.cs`.

Default implementation of `IOmniResourceConverter`. It:

- Holds a reference to an `IOmniResourceBroker`.
- Holds a `WeakReference<IOmniResourceConverterContext>` to avoid strong cycles.
- Maintains a single `ConversionResults` instance.
- Delegates report registration to the context using `ConverterReportRegistry`.
- Calls the context’s `OnConversionResult` with the prepared results.

See [[Converter-Model]] and [[Converter-Contexts]].

---

## PerfTestLog

Defined in `PerfTestLog.cs` (test project).

A helper that conditionally logs performance metrics when the symbol
`OMNIWORKS_PERF_LOG` is defined:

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

Used extensively in `OmniResourceBrokerPerformanceTests.cs`.

See [[Performance-Overview]].

---

## Synthetic Test Contexts

These types live in the test project (`OmniWorks.Tests`) and are invaluable
as usage examples.

### MultiResourceConverterContext

- Allows specifying arbitrary sets of input and output resources.
- Registers corresponding `ConsumerReport` and `ProducerReport` objects.
- Used in baseline, fan‑in/fan‑out, many‑resources, and scaling tests.

### DualResourceProducerContext

- Produces two resources from a single converter.
- Useful for validating producer behavior and isolated resources.

### TestConverterContext

- Generic test context used in multiple correctness tests.
- Records the last `ConversionResults` for assertions.

### FiniteCapacityOptionalConsumerContext

- Models optional consumers with finite capacity per tick.
- Used in finite‑capacity and mixed consumer performance tests.

For how these contexts are used, see:

- `OmniResourceBrokerIntegrationTests.cs`
- `OmniResourceBrokerPerformanceTests.cs`

---

These helper types demonstrate patterns that you can follow in your own host
code when integrating OmniWorks into a larger simulation.
