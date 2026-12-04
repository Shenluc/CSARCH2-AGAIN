# CSARCH2 — Term 1 AY 2026–2027
## Case Project #2: Machine 9 — 8-Way BSA Cache Simulator

> **Live Deployment:** https://shenluc.github.io/CSARCH2-AGAIN/Cache.html  
> **YouTube Walkthrough (5–8 mins):** https://youtu.be/aNffXpue_Rg?si=tY8QPFRZyP2fmRSQ  
> **Group Members:** 
  * `Bolado, Gian`
  * `Crisologo, Maria`
  * `Himala, Tyrese`
  * `Tizon, Lukas`
    
---

### Project Overview & Milestones
We built a web-based interactive cache memory simulator for **Machine 9** to visualize and benchmark **8-Way Block Set Associative (BSA) + LRU** against **8-Way BSA + MRU** side-by-side under identical memory access patterns.

* **Side-by-Side Architecture Engine:** Implemented dual 8-way set-associative cache engines running simultaneously on the same access trace, complete with real-time hit/miss counters, hit/miss rates, Average Memory Access Time (AMAT), and total memory access time.
* **Interactive Trace & Snapshot Modes:** Built a toggleable execution viewer supporting both a **Step-by-step animated trace** (with adjustable playback speed and a *Skip to end* control) and an instant **Final snapshot**, paired with a live scrollable **Text Trace Log**.
* **Comprehensive Test Suite & Edge-Case Verification:** Validated the simulator across all required sequences (**Sequential**, **Mid-repeat**, and **64-block Random**), custom manual inputs, read policy variations (**Non-load-through** vs. **Load-through**), boundary sizes, and invalid input guards.

---

### Technical Discussion & System Specifications

#### Cache Architecture & Mapping Rules
* **Mapping:** 8-Way Block Set Associative ($8$ ways per set)
* **Replacement Policies:** Least Recently Used (LRU) vs. Most Recently Used (MRU)
* **Main Memory:** Fixed at **1024 blocks** (`0` to `1023`)
* **Set Calculation & Placement:**
  $$\text{Sets} = \frac{\text{Cache Blocks}}{8}, \qquad \text{Set Index} = \text{Block Number} \bmod \text{Sets}$$
* **Allocation & Eviction Policy:** Empty ways within a target set are populated first before any eviction occurs. Once all 8 ways in a set are occupied, **LRU** evicts the block with the oldest access timestamp, whereas **MRU** evicts the block with the newest access timestamp.

#### User-Configurable Inputs
* **Block Size:** Parameterized power of 2, minimum `2` words (default: `4` words).
* **Cache Blocks ($n$):** Parameterized power of 2, minimum `8` blocks (default: `16` blocks). *Note: While the general spec allows a 4-block minimum, Machine 9 enforces an 8-block minimum because an 8-way set-associative cache requires at least $8$ blocks to form a single complete set.*
* **Read Policy:** Toggle between **Non-load-through** and **Load-through**.
* **Timing Parameters:** Adjustable **Cache Access Time** (default: `1 ns`) and **Main Memory Access Time** (default: `10 ns/word`).
* **Test Sequences:**
  * **Sequential:** Accesses `0` to `2n - 1` and repeats the sequence twice.
  * **Mid-Repeat:** Accesses `0` to `n - 1`, repeats `0` to `2n - 1` twice, then reverses the entire pattern.
  * **Random (64):** Generates 64 random block indices within `0` to `1023`.
  * **Custom:** Optional manual sequence input for testing targeted edge cases.

#### Latency & AMAT Formulas
Because the specification leaves exact latency constants open, we exposed cache and memory access times in the UI and implemented standard architectural timing models:
* **Cache Hit:** $\text{Cache Time}$
* **Non-Load-Through Miss:** $\text{Cache Time} + (\text{Block Size} \times \text{Memory Time}) + \text{Cache Time}$ *(fetches the entire block into cache before delivering the requested word)*
* **Load-Through Miss:** $\text{Cache Time} + \text{Memory Time}$ *(forwards the requested word directly to the CPU as it arrives while the remainder of the block loads in parallel)*

---

## Overall Comparison (LRU vs. MRU)

For our baseline runs, we used **Block Size = 4 words**, **Cache Blocks = 16** ($2$ sets of $8$ ways), **Cache Time = 1 ns**, and **Memory Time = 10 ns/word** (giving $1\text{ ns}$ for a hit, $42\text{ ns}$ for a non-load-through miss, and $11\text{ ns}$ for a load-through miss).

| Test Case | Total Accesses | Policy | Hits | Misses | Hit Rate | AMAT (Non-Load-Through) | AMAT (Load-Through) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sequential** | 64 | **LRU** | 0 | 64 | 0.00% | 42.00 ns | 11.00 ns |
| **Sequential** | 64 | **MRU** | 16 | 48 | 25.00% | 31.75 ns | 8.50 ns |
| **Mid-Repeat** | 160 | **LRU** | 58 | 102 | 36.25% | 27.14 ns | 7.38 ns |
| **Mid-Repeat** | 160 | **MRU** | 54 | 106 | 33.75% | 28.16 ns | 7.63 ns |
| **Random (64)** | 64 | **LRU / MRU** | ~0–2 | ~62–64 | ~0.00–3.13% | ~40.72–42.00 ns | ~10.69–11.00 ns |

---

## Screenshots & Test Case Analysis

### 1. Sequential Sequence (Baseline: Block Size = 4, Cache Blocks = 16, Non-Load-Through)
![Sequential Test Case](SCREENSHOTS/01_sequential_non_load_through.png)
* **Input & Sequence:** $64$ total accesses (`0..31` repeated twice). Even blocks map to `Set 0` and odd blocks map to `Set 1`, meaning $16$ blocks compete for $8$ ways per set.
* **Observation & Analysis:**
  * **LRU (`0.00%` hit rate — 0 hits, 64 misses):** Once each set fills with blocks `0..15`, blocks `16..31` overwrite the oldest entries (`0..15`). When the sequence loops back to `0`, every block needed has already been evicted, resulting in complete cache thrashing and a `42.00 ns` AMAT (`2688 ns` total).
  * **MRU (`25.00%` hit rate — 16 hits, 48 misses):** Because MRU keeps evicting the most recently loaded block in Way 6, blocks `0..13` remain untouched in Ways 0–5 during the first pass. When the loop restarts at `0`, blocks `0..13` all hit, plus `30` and `31` hit at the end, lowering AMAT to `31.75 ns` (`2032 ns` total).
  * **Winner:** **MRU** performs significantly better on cyclic loops larger than cache capacity.

---

### 2. Mid-Repeat Blocks (Baseline: Block Size = 4, Cache Blocks = 16, Non-Load-Through)
![Mid-Repeat Test Case](SCREENSHOTS/02_mid_repeat_non_load_through.png)
* **Input & Sequence:** $160$ total accesses (`0..15`, `0..31`, `0..31`, followed by the reverse `15..0`, `31..0`, `31..0`).
* **Observation & Analysis:**
  * **LRU (`36.25%` hit rate — 58 hits, 102 misses):** LRU gets `16` immediate hits when `0..15` repeats at the beginning, suffers thrashing during the `0..31` sweep, and then performs strongly once the sequence reverses because the blocks accessed right before the turnaround are still sitting in the cache.
  * **MRU (`33.75%` hit rate — 54 hits, 106 misses):** MRU picks up more hits during the forward `0..31` sweeps, but loses its advantage during the reverse section because it had just evicted the most recently used blocks right before the pattern flipped.
  * **Winner:** **LRU** edges out MRU (`27.14 ns` vs. `28.16 ns` AMAT) because reversing an access sequence creates LIFO/stack locality that favors retaining recently used blocks.

---

### 3. Random Sequence (Baseline: Block Size = 4, Cache Blocks = 16, Non-Load-Through)
![Random Test Case](SCREENSHOTS/03_random_non_load_through.png)
* **Input & Sequence:** $64$ randomly generated block addresses across the full `0..1023` main memory range.
* **Observation & Analysis:**
  * **LRU vs. MRU (`~0.00%–3.13%` hit rate):** Because the cache can only hold $16$ out of $1024$ blocks ($1.56\%$ of main memory) and the requests have no spatial or temporal pattern, both policies show nearly identical hit/miss counts (typically $0$ to $2$ hits) and AMAT (`~40.72–42.00 ns`).
  * **Winner:** **Tie.** Without locality in the access pattern, replacement policy choice makes virtually no difference.

---

### 4. Read Policy Variation: Load-Through (Mid-Repeat, Block Size = 4, Cache Blocks = 16)
![Load-Through Policy](SCREENSHOTS/04_mid_repeat_load_through.png)
* **Input & Sequence:** Same parameters and `160`-access Mid-Repeat sequence as Test Case 2, with Read Policy switched to **Load-through**.
* **Observation & Analysis:**
  * The final cache state, hit counts (`58` for LRU, `54` for MRU), and miss counts (`102` for LRU, `106` for MRU) are identical to Non-load-through because read policy does not change how blocks are mapped or evicted.
  * However, **Load-through** cuts the miss penalty from `42 ns` down to `11 ns` because the requested word is forwarded directly to the CPU as soon as it arrives from memory while the rest of the block loads in parallel, dropping AMAT from `27.14 ns` to `7.38 ns` (LRU) and `28.16 ns` to `7.63 ns` (MRU).

---

### 5. Larger Cache & Recommended Block Size (Block Size = 16, Cache Blocks = 32, Load-Through)
![Larger Cache](SCREENSHOTS/05_larger_cache_32blocks_16words.png)
* **Input & Sequence:** Block Size increased to `16 words` (meeting the spec's recommended `16 words or more`), Cache Blocks increased to `32` ($4$ sets of $8$ ways), running the Sequential test case (`0..63` repeated twice, `128` accesses) with Load-through.
* **Observation & Analysis:**
  * Increasing cache blocks from `16` to `32` splits incoming addresses across `Set 0` through `Set 3` (`block % 4`).
  * Even with $4$ sets, $16$ blocks still map to each set during the `0..63` loop, so **LRU** still experiences $100\%$ misses (`0.00%` hit rate) while **MRU** preserves the first $7$ blocks per set and achieves a `25.00%` hit rate (`32` hits, `96` misses).
  * Under **Load-through**, AMAT stays low (`11.00 ns` LRU / `8.50 ns` MRU) despite the larger `16-word` block size; under Non-load-through, a `16-word` block would increase the miss penalty to `162 ns`.

---

### 6. Minimum Boundary Edge Case (Block Size = 2, Cache Blocks = 8, Non-Load-Through)
![Minimum Edge Case](SCREENSHOTS/06_edge_min_size_8blocks_2words.png)
* **Input & Sequence:** Minimum valid values—Block Size = `2 words` and Cache Blocks = `8 blocks`—running the Sequential test case (`0..15` repeated twice, `32` accesses).
* **Observation & Analysis:**
  * With $8$ cache blocks and $8$-way associativity, $\text{Sets} = \frac{8}{8} = 1$, meaning all blocks map to `Set 0` and the cache effectively operates as a single 8-block fully associative set.
  * **LRU** gets `0` hits (`0.00%` hit rate) while **MRU** gets `8` hits (`25.00%` hit rate), confirming that set indexing and replacement behave properly at the lower boundary. Because Block Size is `2`, each miss only costs `22 ns` instead of `42 ns`.

---

### 7. Step-by-Step Animation Mode (Mid-Run Trace)
![Step-by-Step Animation](SCREENSHOTS/07_step_by_step_animation.png)
* **Input & Sequence:** Baseline Sequential test case viewed in **Step-by-step animation** mode (`500 ms/step`), captured mid-execution.
* **Observation & Analysis:**
  * Demonstrates the live execution trace required by the specs: the active cache way is highlighted in green on a hit or orange on a miss, the statistics table updates dynamically after every memory access, and the scrollable text log records each hit, miss, target way, evicted block, and access latency in real time.

---

### 8. Input Validation & Error Handling
![Validation Error](SCREENSHOTS/08_error_handling_validation.png)
* **Input & Sequence:** Invalid input entered (`Block size = 3`, which is not a power of 2, or `Cache blocks = 4`, which is below the 8-block minimum for an 8-way cache).
* **Observation & Analysis:**
  * Clicking **Run simulation** halts execution before modifying the cache state and displays a clear inline error alert explaining the constraint (`Block size must be a power of 2 and at least 2` / `Cache blocks must be a power of 2 and at least 8`), confirming that invalid edge cases are caught cleanly.
