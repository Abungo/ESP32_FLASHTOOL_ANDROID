## 2024-05-23 - Micro-optimizing array allocations in loop
**Learning:** Replacing repeated `byte[]` allocations (via `Arrays.copyOfRange` or `System.arraycopy`) with offset/length passing did NOT improve CPU time in a 1MB flash benchmark (remained ~43ms). The JVM's allocation in Eden space is extremely fast.
**Action:** Focus on reducing allocations primarily for GC pressure reduction (memory churn), not raw CPU speed, unless allocations are massive or the object construction is expensive.
