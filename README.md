Hi there! This repo contains my Mtech thesis which i presented towards my degree completion in IIT Hyderabad.
This thesis majorly focuses on energy efficient compilation techniques.
Chapterwise but sequential analysis and aplications of methods has been presented. 
Optimizing energy consumption through software alone is complex and underexplored.
Thus this thesis surveys compiler-based techniques—both static and dynamic—that depend heavily on hardware architecture.
It evaluates existing academic, OS-level, and vendor-specific methods across benchmark suites, analyzing energy, execution time, and power on various architectures.
Key findings include the impact of data locality and loop tiling, showing that tiling parameters vary with optimization goals.
Custom tools were developed where needed, and rigorous, reproducible experiments were conducted using open-source support and physical machines.
Chapters-->
       :) Study of Dynamic Frequency Scaling for modern architectures
              This chapter expands upon the core frequency scaling technique, as it is a primary
              contributor to core energy consumption and one of the most established methodologies
              in energy-aware computing. The chapter begins by introducing essential terminology,
              followed by a discussion of related academic work and their relevant shortcomings.
              This is followed by an empirical study of Dynamic Frequency Scaling (DFS) across
              multiple modern architectures, detailing the experimental setup, the recorded observations,
              and a summary of the findings. Finally, the chapter exposes a set of fundamental
              challenges inherent to DFS that justifies the demand for a more effective
              alternative.
        :) Experimental setup and study of Powercapping for Intel machines
              This chapter explores an alternative approach to core frequency scaling by utilizing
              the hardware facility known as Powercapping. A series of experiments were conducted
              to provide empirical answers to key questions surrounding this method and
              to demonstrate its efficacy.
        :) Deriving cache-aware power-roofs for modern architectures
              This chapter outlines the chain-of-thought that motivated our research, which began
              with hardware powercapping and led to the exploration of several related concepts.
              This chapter is important as it lays the foundation for a static, compile-time analysis
              technique for applying optimal powercaps to the package domain.
              The chapter is structured as follows: First, a discussion connects the concepts from
              the previous chapter to the current work. Next, the related work section summarizes
              key papers centered around the Roofline Model. This review leads to an analysis of
              relevant open-source tools and introduces this thesis’s main contribution: an extension
              to an existing tool. A detailed explanation of this extension’s design is provided, and
              the chapter concludes by discussing the potential use cases and applications for the
              developed tool.
Conclusion --> This work first evaluated Dynamic Frequency Scaling (DFS), confirming its limited reliability and inconsistent benefits on modern hardware.
DFS showed poor reproducibility and was often outperformed by built-in power management features. 
On embedded systems, its effectiveness was constrained by thermal limits, making static DFS tuning an unreliable energy optimization method.
Next, hardware power capping was studied and found to be a robust, predictable alternative.
It influenced key hardware parameters like core and uncore frequencies, cache behavior, and package power,
yielding better energy efficiency with minimal performance loss—and occasionally performance gains.
To bridge hardware and software layers, an analytical tool was developed by extending an open-source framework
to generate cache-aware power rooflines for Intel, AMD, and ARM platforms. For the software layer, a custom
LLVM analysis pass was created to estimate arithmetic intensity, though limited to simple iteration spaces.
Loop tiling was also examined under power caps, revealing that optimal tile configurations depend on whether
the goal is performance, energy efficiency, or operation under power constraints.
The study showed a strong link between software structure and hardware power budgets.
