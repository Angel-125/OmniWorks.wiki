# 🏔️ OmniWorks — A Fast, Deterministic Resource Broker for Unity/KSP Mods

Welcome to the **OmniWorks Wiki**, the official documentation hub for the **OmniWorks Resource Broker** — a high-performance, net-metered resource management engine designed for complex simulation environments such as **Kerbal Space Program** mods.

OmniWorks is built to be:

- **Fast** — microsecond-scale per tick  
- **Deterministic** — same input → same output  
- **Modular** — easy to integrate into any converter  
- **Scalable** — from 1 to 1000+ converters  
- **Game-agnostic** — synthetic contexts allow testing w/o KSP  

---

## 📘 What Is OmniWorks?

OmniWorks is a **centralized metered resource broker**.  
Instead of every converter reading/writing vessel resources independently, OmniWorks:

1. **Collects** per-converter producer/consumer reports  
2. **Aggregates** resource totals  
3. **Balances** required and optional consumption  
4. **Allocates** per-converter results  
5. **Returns** a unified ConversionResults package  

This eliminates:

- Resource thrashing  
- Double-counting  
- Order-dependent behavior  
- Excessive PartResource lookups  

---

## 🚀 Why Use OmniWorks?

### ✔️ Strong Guarantees
- Order-independent  
- Race-condition-free  
- Fully deterministic  

### ✔️ Extremely Fast
All performance tests remain in the **microseconds per tick** range.

### ✔️ Supports Advanced Scenarios  
- Multiple producers per resource  
- Required + optional consumers  
- Finite-capacity consumers  
- Hundreds to thousands of resource IDs  
- Isolated resource culling  
- Complex dependency graphs  

---

## 🧪 Performance Test Suite

A full test suite validates:

- Correctness  
- Edge-case handling  
- Determinism  
- Performance guarantees  

📄 **Read the full OmniWorks.Tests performance and readme:**  
[Readme](https://github.com/Angel-125/OmniWorks/blob/main/Source/OmniWorks/OmniWorks.Tests/Readme.md)

[Performance](https://github.com/Angel-125/OmniWorks/blob/main/Source/OmniWorks/OmniWorks.Tests/Performance.md)

---

## 📂 Documentation Index

### **Architecture**
- [[Resource-Broker]]
- [[Converter-Model]]
- [[Converter-Contexts]]
- [[Ledger-Refresh-System]]

### **Performance**
- [[Performance-Overview]]
- [[Performance-Test-Suite]]
- [[Performance-Results]]

### **Developer Guide**
- [[Getting-Started]]
- [[Writing-a-Converter]]
- [[Using-the-Broker-in-Game-Code]]
- [[FAQ]]

### **Reference**
- [[Public-Interfaces]]
- [[Data-Models]]
- [[Helper-Types]]
- [[Glossary]]

---

## ✨ Contributing

If you'd like to contribute improvements, performance scenarios, additional tests, or help expand the reference docs, feel free to open an issue or submit a PR.

---

## 💬 About the Author

Created by **mgb125 (Discord)** — aerospace modder, performance fanatic, and purveyor of shiny duct tape.
