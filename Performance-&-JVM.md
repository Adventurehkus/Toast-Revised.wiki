# ⚡ Performance Calibration & JVM Settings

Toast Revised is designed to perform well using Minecraft's default Java settings. However, for systems with enough available memory, adjusting the JVM arguments can help improve frame consistency and reduce garbage collection pauses.

---

## Recommended JVM Arguments

Allocate **8 GB** of RAM and use the following JVM arguments:

```text
-Xms8G -Xmx8G -XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M -Xss4M
```

> **Note:** Only allocate 8 GB of RAM if your system has enough available memory. For most players, allocating **4–8 GB** is recommended.

---

## What These Arguments Do

### `-Xms8G -Xmx8G`

Sets both the minimum and maximum heap size to **8 GB**, preventing Java from constantly resizing memory during gameplay. This can help reduce stuttering caused by memory allocation.

### `-XX:+UseG1GC`

Enables the **Garbage-First (G1) Garbage Collector**, which is optimized for applications like Minecraft that benefit from shorter garbage collection pauses.

### `-XX:G1NewSizePercent=20`

Allocates approximately **20%** of the heap to the young generation, helping improve the handling of newly created objects.

### `-XX:G1ReservePercent=20`

Reserves **20%** of the heap as free space, reducing the chance of memory pressure during gameplay.

### `-XX:MaxGCPauseMillis=50`

Sets a target maximum garbage collection pause time of **50 milliseconds**, helping maintain smoother frame pacing.

### `-XX:G1HeapRegionSize=32M`

Uses **32 MB** heap regions, which can improve memory management on systems with larger heap sizes.

### `-Xss4M`

Sets the thread stack size to **4 MB**, providing additional space for threads that require deeper stack usage.

---

## Recommendations

- Allocate **4–8 GB** of RAM depending on the amount of memory installed in your system.
- Avoid allocating all available system memory to Minecraft, as the operating system and background applications also require RAM.
- These JVM arguments are intended for **Java 21**, which is used by modern Minecraft versions.
- If Minecraft already runs smoothly on your system, changing JVM arguments may provide little or no noticeable improvement.