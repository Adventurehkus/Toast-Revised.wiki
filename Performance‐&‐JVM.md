
# 🚀 Wiki Page 2: `Performance-&-JVM.md`

# ⚡ Performance Calibration & JVM Engine

To unlock the maximum framerate potential of Toast Revised, the runtime environment requires precise garbage collection handling and optimized memory allocation. Below is the official runtime engine profile recommended for launching this pack.

## ⚙️ Recommended JVM Arguments

For optimal garbage collection behavior, reduced micro-stutters, and sustained frame pacing, copy and paste the following arguments into your launcher profile (Prism, Modrinth, or CurseForge):

```text
-Xms8G -Xmx8G -XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M -Xss4M

```

### 🔬 Technical Breakdown of the Arguments

* **`-Xms8G -Xmx8G`**
Locks the initial and maximum memory allocation tightly at 8 GB. This prevents the Java Virtual Machine from constantly resizing its memory footprint mid-game, eliminating a major source of aggressive frame drops.
* **`-XX:+UseG1GC`**
Activates the Garbage-First (G1) Garbage Collector. G1 is superior for high-memory gaming configurations because it splits the heap into smaller regions and prioritizes cleaning up the ones filled with the most "garbage" first.
* **`-XX:G1NewSizePercent=20` & `-XX:G1ReservePercent=20**`
Sets explicit boundaries for memory allocation spaces. Reserving 20% ensures that there is always a safe buffer zone for temporary objects created by heavy chunk rendering and entity updates, preventing sudden memory exhaustion.
* **`-XX:MaxGCPauseMillis=50`**
Instructs the collector to strictly target a maximum pause time of 50 milliseconds per cycle. This shifts garbage collection into fast, unnoticeable micro-bursts instead of long, distracting freezes.
* **`-XX:G1HeapRegionSize=32M`**
Increases the region block sizing to 32MB. This is ideal for managing large quantities of asset data (like 3D block models and animation maps) without overwhelming the GC tracking tables.
* **`-Xss4M`**
Expands the thread stack size to 4MB, allowing heavy background math routines (such as sound physics calculations and pathfinding) ample space to compute safely.
