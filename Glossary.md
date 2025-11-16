# Glossary

A quick reference for key terms used throughout the OmniWorks documentation.

---

## Broker

The **OmniResourceBroker** instance that coordinates resource flows between
converters using a net‑metered approach.

See [[Resource-Broker]].

---

## Converter

An entity that consumes and/or produces resources.

- Defined via `IOmniResourceConverter` / `OmniResourceConverter`.
- Backed by a host‑specific context (`IOmniResourceConverterContext`).

See [[Converter-Model]].

---

## Context (Converter Context)

A host‑specific implementation of `IOmniResourceConverterContext` that:

- Knows how to read/write the real resource system.
- Registers `ConsumerReport` / `ProducerReport` instances.
- Applies `ConversionResults`.

See [[Converter-Contexts]].

---

## ConsumerReport

Describes a unit of resource requested by a converter for this tick.

Key fields:

- `ResourceId`
- `AmountRequestedPerSec`
- `IsOptional`
- `AmountGrantedPerTick`
- `IsBrokered`

See [[Data-Models]].

---

## ProducerReport

Describes a unit of resource offered by a converter for this tick.

Key fields:

- `ResourceId`
- `AmountOfferedPerSec`
- `AmountUsedPerTick`
- `IsBrokered`

See [[Data-Models]].

---

## ConversionResults

Per‑converter, per‑tick report of what happened:

- Which consumer/producer reports were brokered.
- How much was granted/used.
- Which reports were left unbrokered.

See [[Data-Models]].

---

## ConverterReportRegistry

Temporary container used by contexts to register their consumer and producer
reports for a given tick.

See [[Converter-Contexts]].

---

## Isolated Resource

A resource ID that has:

- Producers but no consumers, or
- Consumers but no producers.

The broker excludes these from its internal ledger and marks their reports
as `IsBrokered = false` so the host can handle them directly.

See [[Ledger-Refresh-System]].

---

## Required vs Optional Consumers

- **Required** (`IsOptional = false`):
  - Represent essential consumption that should be prioritized.
- **Optional** (`IsOptional = true`):
  - Represent consumption that happens only if there is surplus after
    required consumers are satisfied.

See [[Data-Models]] and [[Performance-Test-Suite]].

---

## Ledger

The broker’s internal data structures that represent:

- Which converters touch which resources.
- Aggregated totals per resource.
- Mappings from resource IDs to producer/consumer reports.

Rebuilt whenever `NeedsRefresh` is true.

See [[Ledger-Refresh-System]].

---

## NeedsRefresh

A flag indicating that the broker must rebuild its ledger before the
next allocation step.

- Exposed on `IOmniResourceBroker`.
- Also present on converters and forwarded by `OmniResourceConverter`.

See [[Ledger-Refresh-System]] and [[Converter-Model]].
