# FAQ

## General

### Q: What problem is OmniWorks solving?

**A:** It solves the problem of many converters independently reading/writing the
same resource stores in arbitrary order, which leads to:

- Non‑deterministic behavior.
- Order‑dependent bugs.
- Double‑counting or under‑counting flows.

By centralizing resource allocation in a **net‑metered broker**, OmniWorks
provides deterministic, scalable, and debuggable resource flows.

---

### Q: Do converters have to both consume and produce resources?

**A:** No. Converters can:

- Only consume (e.g. a heater).
- Only produce (e.g. a solar panel).
- Do both (e.g. a refinery).

The broker handles each case and will mark reports as **brokered** or
**unbrokered** depending on whether matching flows exist.

---

## Broker Behavior

### Q: When does the ledger get rebuilt?

**A:** When `IOmniResourceBroker.NeedsRefresh` is `true`, which happens when:

- A converter is registered.
- A converter is unregistered.
- A converter sets its own `NeedsRefresh` flag.

The next `RunConverters(deltaTime)` call then rebuilds internal data structures.
See [[Ledger-Refresh-System]] for details.

---

### Q: What is an “isolated resource”?

**A:** A resource that has:

- At least one producer but no consumers, or
- At least one consumer but no producers.

The broker’s job is to connect producers and consumers. Isolated resources are
not worth brokering; the broker marks such reports as `IsBrokered = false` and
excludes them from its internal ledger. The host is free to handle them directly.

---

### Q: How are optional consumers handled?

**A:** Optional consumers (`IsOptional = true`) are satisfied **after** required
consumers. The broker:

1. Computes how much required consumption can be satisfied.
2. Uses any remaining surplus to satisfy optional consumers, possibly partially.

This is covered in the mixed and finite‑capacity performance tests. See:

- [[Performance-Test-Suite]]
- `FiniteCapacityOptionalConsumerContext` in the test project.

---

## Integration

### Q: Does the broker directly modify my resource stores?

**A:** No. It only computes *how much* should flow per converter per tick.

The **context** (`IOmniResourceConverterContext`) applies the results to your
resource system in `OnConversionResult(ConversionResults results)`.

---

### Q: Can I call the broker from multiple threads?

**A:** The provided implementation is designed for **single‑threaded** use
per broker instance, driven once per simulation tick. If you need multi‑threading,
you should:

- Ensure calls to `RunConverters` and converter registration are serialized.
- Or add appropriate synchronization in your host project.

The tests assume single‑threaded usage.

---

### Q: How do I debug issues in my converter?

**A:** Recommended steps:

1. Log the reports you register in `RegisterReports`.
2. Inspect `ConversionResults` in `OnConversionResult`.
3. Compare:
   - `AmountRequestedPerSec` vs `AmountGrantedPerTick`.
   - `AmountOfferedPerSec` vs `AmountUsedPerTick`.
4. Check `IsBrokered`:
   - `false` usually means the resource is isolated or was culled.

You can also look at `OmniResourceBrokerIntegrationTests.cs` for examples of
assertions against those values.

---

## Performance

### Q: How do I see performance metrics?

**A:** Define the symbol `OMNIWORKS_PERF_LOG` for the `OmniWorks.Tests` project:

```xml
<PropertyGroup>
  <DefineConstants>OMNIWORKS_PERF_LOG</DefineConstants>
</PropertyGroup>
```

Then run the performance tests; logs will appear in:

- Test Explorer standard output.
- The “Tests” category in the Output window.

See [[Performance-Overview]] and [[Performance-Test-Suite]].

---

### Q: What happens if I add hundreds of converters?

**A:** The scaling test (`Broker_Performance_ScalingWithConverterCount_IsUnderBudget`)
verifies that cost scales approximately **linearly** with converter count (10 → 100 → 1000).

If your scenario is more complex, you can:

- Add your own performance tests.
- Adjust budgets as necessary for your hardware.

---

For more detailed topics, see the other pages in this wiki:

- [[Resource-Broker]]
- [[Converter-Model]]
- [[Converter-Contexts]]
- [[Performance-Overview]]
