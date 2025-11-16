# Ledger Refresh System

## Overview

The **ledger** is the broker’s internal model of:

- Which converters touch which resources.
- Which reports belong to which converter.
- Which resources are worth brokering (have both producers and consumers).

The **refresh system** ensures that this ledger stays correct as converters
are added, removed, or change their behavior over time.

The central flag is:

```csharp
bool IOmniResourceBroker.NeedsRefresh { get; set; }
```

When `NeedsRefresh` is `true`, the next call to `RunConverters(deltaTime)` triggers
a full ledger rebuild.

---

## When the Ledger Is Marked Dirty

The ledger is marked dirty when:

- A converter is **registered**:
  - `RegisterResourceConverter` sets `NeedsRefresh = true`.
- A converter is **unregistered**:
  - `UnregisterConverter` sets `NeedsRefresh = true`.
- A converter’s own `NeedsRefresh` is set to `true`:
  - The default `OmniResourceConverter` forwards that change to the broker:
    ```csharp
    if (resourceBroker != null)
        resourceBroker.NeedsRefresh = value;
    ```

Any structural change that affects which resource IDs appear in reports should
set the converter’s `NeedsRefresh` flag.

---

## Refresh Flow (High Level)

On each call to `RunConverters(deltaTime)`:

1. **Check `NeedsRefresh`**
   - If `false`, the broker can reuse existing mappings between converters and resources.
   - If `true`, it calls an internal `RefreshLedgerIfNeeded` routine and clears the flag.

2. **Rebuild Internal State**
   - Re‑enumerate all converters’ reports (using `ConverterReportRegistry`).
   - Reconstruct mappings such as:
     - `convertersByResourceId`
     - `producerReportsByResourceId`
     - `consumerReportsByResourceId`
   - Rebuild `knownResourceIds`.

3. **Cull Isolated Resources**
   - Find any resource IDs that do not have at least one producer and one consumer.
   - For those resources:
     - Remove them from the broker’s dictionaries.
     - Set `IsBrokered = false` for their reports.
   - Remaining resources are considered **brokered**.

4. **Build Totals and Allocate**
   - Once the ledger has been refreshed, subsequent ticks can call `BuildTotals` and
     perform the normal allocation logic.

This design ensures that day‑to‑day `RunConverters` calls are cheap, and only topology
changes trigger a more expensive recalculation.

---

## Isolated Resources

A resource is **isolated** when:

- It has **only producers** and no consumers, or
- It has **only consumers** and no producers.

The broker’s job is to connect producers and consumers. If it can’t do that for a given
resource, it steps aside and lets host logic handle it directly.

When a resource is isolated:

- The broker removes that `resourceId` from `knownResourceIds`.
- All associated `ConsumerReport` / `ProducerReport` instances:
  - Remain visible in `ConversionResults`.
  - Are marked `IsBrokered = false`.
- They appear in:
  - `ConversionResults.UnbrokeredConsumerReports`
  - `ConversionResults.UnbrokeredProducerReports`

This behavior is covered by integration tests such as:

- Producer‑only scenarios.
- Consumer‑only scenarios.
- Mixed topologies where some resources are shared and others are local.

For more, see [[Resource-Broker]] and [[OmniResourceBrokerIntegrationTests]] (in the test project).

---

## Performance Considerations

The refresh system is intentionally **lazy**:

- `NeedsRefresh` is only honored at the start of `RunConverters`.
- If nothing changes, `NeedsRefresh` stays `false`, and the ledger is reused.

There is a dedicated performance test:

- **Performance Test 7 – Worst-Case Ledger Refresh Under High Converter Churn**
  - Forces the broker to rebuild the ledger on *every* tick.
  - Ensures that even this degenerate case stays well under the defined budget.

This gives you confidence that:

- Your normal runtime behavior (where structure changes infrequently) is very fast.
- Even worst‑case structural churn won’t tank your frame time.

For a discussion of the performance suite and budgets, see:

- [[Performance-Overview]]
- [[Performance-Test-Suite]]
- [[Performance-Results]]
