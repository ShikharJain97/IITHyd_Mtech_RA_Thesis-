# M.Tech Thesis – Energy-Efficient Compilation Techniques

Hi there! 👋  
This repository contains my M.Tech thesis, presented towards the completion of my degree at **IIT Hyderabad**.  
The thesis primarily focuses on **energy-efficient compilation techniques**, exploring both static and dynamic methods with a strong emphasis on hardware-aware optimizations.

## Overview

Optimizing energy consumption purely through software is a complex and underexplored area. This thesis surveys compiler-based techniques that rely heavily on hardware architecture. It evaluates academic, OS-level, and vendor-specific methods across benchmark suites, analyzing:

- Energy consumption  
- Execution time  
- Power dissipation  

Key findings include the impact of **data locality** and **loop tiling**, showing that tiling parameters vary depending on optimization goals. Custom tools were developed where necessary, and experiments were conducted using open-source support and physical machines to ensure reproducibility.

---

## Chapters

### 📘 1. Study of Dynamic Frequency Scaling (DFS)
- Explores core frequency scaling as a key contributor to energy consumption.
- Reviews existing literature and identifies limitations.
- Presents empirical results across modern architectures.
- Highlights challenges with DFS, including poor reproducibility and limited effectiveness on embedded systems.

### ⚙️ 2. Experimental Setup and Study of Power Capping
- Investigates power capping as an alternative to DFS.
- Demonstrates its robustness and predictability.
- Analyzes its impact on core/uncore frequency, cache behavior, and package power.
- Shows improved energy efficiency with minimal or even positive performance impact.

### 📊 3. Deriving Cache-Aware Power Rooflines
- Connects power capping insights to static compile-time analysis.
- Reviews related work on the Roofline Model.
- Extends an open-source tool to generate cache-aware power rooflines for Intel, AMD, and ARM platforms.
- Discusses design, use cases, and applications of the developed tool.

---

## 🧠 Conclusion

- DFS is unreliable and often redundant due to modern hardware’s built-in power management.
- Power capping emerges as a superior alternative for energy optimization.
- A custom analytical tool bridges hardware and software layers, enabling cache-aware roofline modeling.
- LLVM analysis pass was developed to estimate arithmetic intensity (limited to simple iteration spaces).
- Loop tiling under power caps reveals that optimal configurations depend on performance, energy goals, and power constraints.
- The study establishes a strong link between software structure and hardware power budgets.

---

Feel free to explore the chapters and tools included in this repository. Contributions and feedback are welcome!
