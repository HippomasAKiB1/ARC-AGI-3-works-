## Context Document: Bidirectional Program Induction with Reusable Explanation Trees for ARC

**Title:** Bidirectional Program Induction with Reusable Explanation Trees for ARC

**One‑Sentence Contribution:**  
We show that symbolic programs verified bidirectionally can be represented as explanation trees, stored in an abstraction memory, and recombined across tasks — enabling measurable abstraction transfer without retraining.

**Central Hypothesis (Falsifiable):**  
Bidirectional verification coupled with reusable explanation trees enables symbolic programs to transfer more effectively across ARC tasks than forward‑only symbolic induction, leading to measurable growth in abstraction reuse.

---

### 1. Motivation and Background

The ARC (Abstraction and Reasoning Corpus) benchmark measures a system’s ability to infer abstract transformation rules from very few visual grid examples. Most existing approaches either:
- use end‑to‑end neural networks that lack interpretability and fail to acquire systematic rules, or
- rely on symbolic search over a library of hand‑coded transformations, which cannot transfer learned concepts to new puzzles.

We address a key missing capability: **learning reusable reasoning fragments that accumulate over time**. Humans do not solve each new puzzle from scratch; they decompose it into previously understood sub‑concepts. Our framework explicitly represents those sub‑concepts as explanation trees and reuses them.

The system is deliberately symbolic – no neural network is used – to keep the reasoning transparent, reproducible, and tractable within an 8‑week timeline.

---

### 2. System Overview

```
ARC Grid Pairs
    │
 Scene Graph Extraction (deterministic)
    │
 Symbolic Program Search over an invertible DSL
    │
 Forward Execution → Candidate Output
 Inverse Execution ← Candidate Input
    │
 Bidirectional Consistency Check (exact match required)
    │
 Explanation Tree Builder (AST + confidence + subgraph mapping)
    │
 Abstraction Memory (indexed by Weisfeiler–Lehman graph hashes)
    │
 Test‑Time Subtree Retrieval & Recombination
```

---

### 3. Key Components

#### 3.1 Scene Graph Extraction
- Input: raw 2D grid.
- Output: a graph where each node is an object (connected component) with properties (colour, area, bounding box, centroid) and edges represent spatial relationships (adjacent, inside, above, etc.).
- Fully deterministic, built with `scikit-image` and `numpy`.

#### 3.2 Invertible Domain‑Specific Language (DSL)
A minimal set of ~15 primitives that operate on scene graphs. Each primitive is classified as reversible or irreversible, and reversible primitives have a mathematically defined inverse.

| Primitive | Inverse | Reversible? |
|-----------|---------|-------------|
| `move(D, k)` | `move(-D, k)` | ✅ |
| `rotate(θ)` | `rotate(-θ)` | ✅ |
| `recolor(c₁→c₂)` | `recolor(c₂→c₁)` | ✅ (if bijective) |
| `reflect(axis)` | `reflect(axis)` (self‑inverse) | ✅ |
| `delete(obj)` | — | ❌ |
| `merge(obj₁, obj₂)` | — | ❌ |
| `fill_enclosed()` | — | ❌ |
| `extract_largest` | — | ❌ |

Programs are sequences (or trees) of these primitives. An **Invertibility Index (II)** is computed for each program:  
\[
\text{II} = \frac{\text{reversible operations}}{\text{total operations}}
\]

#### 3.3 Symbolic Search with Beam Search
- Search space: all valid compositions of DSL primitives up to a maximum depth.
- Strategy: beam search with beam width \( B = 10 \)–\( 20 \).
- Each candidate is scored by a **program cost**:  
  \[
  \text{cost} = \alpha \cdot \text{length} + \beta \cdot \text{graph modifications} + \gamma \cdot \text{(1 - II)}
  \]
- The beam is pruned to retain the lowest‑cost programs.
- Rationale for beam search: deterministic, easy to reproduce, naturally balances exploration and a simplicity prior.

#### 3.4 Bidirectional Verification
For each candidate program:
1. Apply program to the training input graph to obtain predicted output graph.
2. Check exact match with the ground‑truth training output graph (forward consistency).
3. Apply the **inverse program** (by reversing the sequence and using primitive inverses) to the training output graph; check exact match with the training input graph (backward consistency).
4. If any irreversible primitive is encountered during inverse execution, that part of the graph is compared using a masked equality – only the reversible portion is checked. The pass criteria is recorded separately as “strict” or “relaxed.”

Programs that pass bidirectional verification form a much smaller, more reliable hypothesis set. The **Bidirectional Consistency Rate (BCR)** is the fraction of candidates that pass.

#### 3.5 Explanation Trees
- The selected minimum‑cost, bidirectionally verified program is converted into an abstract syntax tree (AST).
- Each node is annotated with:
  - the operation,
  - the subgraph it operates on (represented by a canonical WL‑hash),
  - its confidence (e.g., based on consistency across training examples).
- The explanation tree **is** the explanation; it is both human‑readable and machine‑usable.

#### 3.6 Abstraction Memory and Retrieval
- The memory is a key‑value store: **key = WL‑hash** of the subgraph a subtree operates on, **value = the subtree**.
- After solving a task, all subtrees (nodes or small branches) are stored in memory, indexed by their input subgraph hashes.
- When solving a new task, before searching, the system extracts scene graph subgraphs, computes their WL‑hashes, and queries the memory. If a hash matches, that subtree is instantiated in the new program, bypassing search for that part.
- Similarity is thus formally defined by Weisfeiler–Lehman graph isomorphism, not heuristics.

#### 3.7 Genuine Transfer
- To prove real abstraction transfer, we perform the key experiment: after solving Task A, we delete its raw program but keep the stored explanation tree. Task B is then solved using only retrieved subtrees (plus minimal search for the remaining parts). If Task B succeeds, the system has transferred concepts, not just cached solutions.

---

### 4. Evaluation Metrics

1. **Bidirectional Consistency Rate (BCR)** – fraction of beam candidates surviving bidirectional verification. Reported alongside the Invertibility Index to separate cases where many irreversible primitives are required.
2. **Abstraction Transfer Score (ATS)** – for a task solved with memory,  
   \[
   ATS = \frac{\text{number of nodes in explanation tree reused from memory}}{\text{total number of nodes in explanation tree}} \in [0,1]
   \]
3. **Learning Curve of Abstraction** – plot ATS vs. number of tasks seen in a sequential exposure experiment (200 public ARC tasks). A rising curve indicates accumulating abstraction capability.
4. **Correlation Analyses** – validate ATS by checking its correlation with:
   - Search time (negative → less search when reuse is high)
   - Program length (negative → shorter programs)
   - Task success rate (positive → transfer aids accuracy)

---

### 5. Experiment Plan & Ablations

#### Main Experiment
- Train memory on 200 public ARC training tasks in a sequential online fashion.
- Measure ATS on each task **before** adding its explanation tree to memory (to avoid self‑reuse trivially inflating ATS).
- Report final ATS, BCR, and the abstraction learning curve.

#### Ablations (each removes one pillar)
1. **Forward‑Only Verification** – no backward check, same memory.
2. **No Memory** – bidirectional verification but solves every task from scratch (ATS = 0 by definition).
3. **Random Memory** – random indexing instead of WL‑hash, to demonstrate that structured similarity is crucial.
4. **Full System (ours)** – bidirectional + structured memory.

#### Genuine Transfer Probe
- Select pairs of tasks that share a known sub‑concept (e.g., both require “find largest enclosed area”). Solve Task A, delete its program, and test if Task B can be solved using only the retrieved “find largest enclosed area” subtree.

---

### 6. 8‑Week Feasibility Overview

| Week | Focus |
|------|-------|
| 1 | Scene graph builder + invertible DSL definition. |
| 2 | Beam search engine over DSL. |
| 3 | Bidirectional verifier (forward + inverse execution). |
| 4 | Explanation tree builder + memory indexing (WL‑hashing). |
| 5 | Memory retrieval + subtree recombination for transfer. |
| 6 | Sequential experiment on 200 tasks; compute ATS & learning curve. |
| 7 | Ablations, genuine transfer experiment, metric correlations. |
| 8 | Write and polish paper; prepare figures. |

---

### 7. Literature Review (Pre‑Implementation)
Before coding, compile a table of existing ARC symbolic/program‑induction solvers, noting their representation, search, verification, reuse, and explainability. This will position our contribution as the unique combination of bidirectional verification and reusable explanation trees.

---

**Final Remarks:**  
This document describes a self‑contained, testable research hypothesis. Every component is justified, every metric is defined, and the experiments are designed to isolate the central claim. The implementation is achievable by a small team in 8 weeks using Python, NumPy, and standard graph libraries.

---

## Detailed 8‑Week Day‑Wise To‑Do List

The following plan assumes **7 working days per week** (as in a hackathon sprint). Each day’s task is explained with its purpose and expected outcome.

---

### Week 1: Scene Graphs & DSL

**Day 1 – Understand ARC data & set up environment**
- Task: Download the public ARC dataset (training tasks). Create a Python project with Jupyter notebooks. Read through 20 diverse tasks manually to internalize the variety of transformations.
- Why: Build intuition; ensure the DSL can cover common patterns.

**Day 2 – Implement grid parser**
- Task: Write a function `parse_grid(grid)` that returns a 2D NumPy array. Add utility to visualise grids with colour mapping.
- Why: Foundation for all downstream processing.

**Day 3 – Connected component extraction**
- Task: Use `scipy.ndimage.label` to find objects (connected components) in a grid. For each object, compute: colour, pixel area, centroid, bounding box.
- Why: Objects are the atomic units of reasoning.

**Day 4 – Spatial relations extraction**
- Task: For each pair of objects, determine relationships: adjacent (touching), inside (one bbox contained in another), above/below/left/right (centroid comparisons), aligned (rows/columns). Build edges accordingly. Store graph as a NetworkX graph.
- Why: Transforms pixel data into structured relations.

**Day 5 – Define DSL primitives (list + semantics)**
- Task: Draft the complete set of 15 primitives. For each, write a clear definition: input graph → output graph. Classify as reversible/irreversible. Define the inverse explicitly for reversible ones.
- Why: The DSL determines the expressive power of the system.

**Day 6 – Implement DSL primitives (Part 1)**
- Task: Code the reversible primitives (`move`, `rotate`, `recolor`, `reflect`) and their inverses. Test each on small hand‑crafted scene graphs.
- Why: Ensure correct execution before search.

**Day 7 – Implement DSL primitives (Part 2)**
- Task: Code irreversible primitives (`delete`, `merge`, `fill_enclosed`, `extract_largest`, etc.). Document the “masked comparison” logic for backward verification later.
- Why: Completes the operation library.

---

### Week 2: Symbolic Search

**Day 8 – Design the program representation**
- Task: Decide how a program is represented (e.g., list of operations, each operation = (op_name, args)). Write a function `execute(program, graph)` that applies the program to an initial scene graph.
- Why: Makes the search ready to generate and evaluate candidates.

**Day 9 – Implement beam search skeleton**
- Task: Write a beam search loop that generates sequences of primitives up to max depth. At each step, apply the operation and compute the cost function (`α*length + β*graph_modifications + γ*(1-II)`). Keep top‑B programs.
- Why: Core search engine.

**Day 10 – Graph modification cost metric**
- Task: Implement a function to measure `graph_modifications` between the original graph and the modified graph (e.g., sum of node/edge edit distances). Integrate into cost.
- Why: The cost guides search toward minimal changes, a simplicity bias.

**Day 11 – Search on a few toy ARC tasks (forward only)**
- Task: Pick 3 simple ARC tasks (e.g., single object move, colour change). Run beam search using only forward execution – check if output graph matches training output.
- Why: Debug the search and DSL coverage.

**Day 12 – Tune beam width and max depth**
- Task: Experiment with different beam widths (5, 10, 20) and depths (4–8) on the 3 tasks. Record success rate and runtime. Settle on reasonable defaults.
- Why: Balance completeness and tractability.

**Day 13 – Add minimum‑cost selection among valid programs**
- Task: After beam search, filter programs that forward‑match, then pick the one with lowest cost. Verify on the toy tasks.
- Why: Principled selection instead of “first valid”.

**Day 14 – Write a small test harness**
- Task: Create a script that takes an ARC task (train+test), runs the search on training examples, and applies the selected program to the test input. Output predicted test grid. Evaluate on 5 simple tasks.
- Why: End‑to‑end pipeline for forward‑only symbolic induction, ready to compare later.

---

### Week 3: Bidirectional Verification

**Day 15 – Implement inverse program construction**
- Task: Write a function `inverse_program(program)` that reverses the sequence and replaces each primitive with its inverse (if reversible). For irreversible primitives, mark them as “skip with masked comparison”.
- Why: Enables backward execution.

**Day 16 – Implement backward execution with masking**
- Task: Modify `execute` to accept a direction flag. For backward, apply inverse operations; when hitting an irreversible op, record that node, skip the op, and later compare only the reversible part of the graph.
- Why: Faithful bidirectional check.

**Day 17 – Integrate backward check into search filter**
- Task: After forward‑matching, run backward check. Retain only programs that pass both (or meet the relaxed mask criteria). Compute BCR for each search run.
- Why: The central innovation.

**Day 18 – Compute Invertibility Index for each candidate**
- Task: During program generation, count reversible vs. total ops, compute II. Log alongside BCR.
- Why: Contextualizes BCR; shows that low BCR on low‑II tasks is expected.

**Day 19 – Test bidirectional search on same 5 tasks**
- Task: Run the full bidirectional pipeline on the 5 simple tasks. Compare the programs found (should be more precise) and the number of candidates pruned.
- Why: Validate that bidirectional verification reduces hypothesis space.

**Day 20 – Analyse false positives pruned**
- Task: For one task, manually examine programs that pass forward but fail backward. Document a case where a wrong rule accidentally produced the correct output.
- Why: Provides a concrete example for the paper’s motivation.

**Day 21 – Optimise inverse execution**
- Task: Ensure backward check is fast (e.g., avoid deep copies, use graph hashing). Profile and speed up if necessary.
- Why: Search must be efficient for 200‑task experiments.

---

### Week 4: Explanation Trees & Abstraction Memory

**Day 22 – Design explanation tree structure**
- Task: Define the tree node class: `type`, `op`, `input_subgraph_hash`, `confidence`, `children`. Decide mapping from program to tree: each operation becomes a node; nested operations (if any) form subtrees.
- Why: This tree is the reusable knowledge unit.

**Day 23 – Implement program → explanation tree converter**
- Task: Write a function that takes a program and the execution trace (subgraphs before each operation) and produces the tree. Annotate with WL‑hash of input subgraph at each node.
- Why: Turns a flat program into a hierarchical, hash‑indexed representation.

**Day 24 – Implement Weisfeiler‑Lehman (WL) graph hashing**
- Task: Code WL kernel for our scene graphs. Initial node labels: string concat of colour, shape features. Iterate: aggregate neighbour labels, hash. Final hash is the canonical signature.
- Why: Formal, deterministic similarity measure for subgraph indexing.

**Day 25 – Implement Abstraction Memory (key‑value store)**
- Task: Create a memory dictionary. After solving a task, for each node in the explanation tree, compute its input subgraph’s WL‑hash, store `(hash → subtree)`. Use a simple pickled dict.
- Why: Enables retrieval based on structural equivalence.

**Day 26 – Build memory from first 10 tasks (manual sequence)**
- Task: Run the full pipeline (scene graph → search → bidirectional → tree) on 10 diverse ARC tasks. Populate the memory. Inspect stored subtrees.
- Why: Verify that meaningful subtrees are being stored.

**Day 27 – Implement retrieval query**
- Task: Write a function that, given a new task’s scene graph, extracts all subgraphs (e.g., using sliding windows over connected components), computes WL‑hashes, and queries the memory. Return a set of applicable subtrees.
- Why: Retrieval logic for transfer.

**Day 28 – Test retrieval on a task that reuses a concept**
- Task: Manually pick two tasks that share a sub‑transformation (e.g., both move a blue object right). Train on task 1, then attempt to retrieve subtrees for task 2. Print matches.
- Why: Prototype the reuse mechanism.

---

### Week 5: Subtree Recombination & Genuine Transfer

**Day 29 – Design subtree recombination strategy**
- Task: When solving a new task, if a retrieved subtree matches a subgraph, instantiate that operation in the program template at that point. The rest of the program is filled by search.
- Why: Composes known concepts with new reasoning.

**Day 30 – Integrate retrieval into search pipeline**
- Task: Before beam search, query memory. For each matched subgraph, pre‑fill that operation node. Then run search on the remaining unspecified parts.
- Why: Reduces search space using transferred knowledge.

**Day 31 – Test on task pairs (simple transfer)**
- Task: Use the manually selected pair from Day 28. After training on task A, delete task A’s raw program but keep memory. Solve task B with retrieval. Check if task B succeeds.
- Why: Direct test of genuine transfer (the critical experiment).

**Day 32 – Handle multiple retrievals & conflicts**
- Task: What if two different subtrees from memory claim the same subgraph? Implement a conflict resolution (e.g., choose subtree with highest confidence from original training). Add confidence score to tree nodes based on how many training examples verified that step.
- Why: Robust retrieval.

**Day 33 – Confidence annotation of trees**
- Task: Modify tree builder to assign confidence per node. For training tasks, if a node’s operation was consistent across all examples, confidence = 1.0; else down‑weighted. Store confidence in memory.
- Why: Makes retrieval prioritise reliable concepts.

**Day 34 – Run pipeline on first 20 tasks sequentially**
- Task: In an online loop, for task i: solve using memory (after task 1), compute ATS (nodes reused / total nodes), add its tree to memory, move to next. Log ATS values.
- Why: First glimpse of learning curve.

**Day 35 – Debug memory blow‑up & hashing collisions**
- Task: Check memory size, ensure no duplicate subtrees. If WL‑hash collisions occur, add a second hash (e.g., exact subgraph isomorphism check) for disambiguation.
- Why: Practical engineering for 200‑task run.

---

### Week 6: Large‑Scale Experiment & Metrics

**Day 36 – Prepare full 200‑task dataset**
- Task: Download and curate the 200 public ARC training tasks. Exclude any that require perception beyond the DSL (if necessary, note them). Create a data loader that yields tasks sequentially.
- Why: Ready for the main experiment.

**Day 37 – Run sequential online experiment (Part 1: tasks 1–100)**
- Task: Execute the online loop. For each task, log: task ID, success (1/0), BCR, II, ATS, search time, program cost.
- Why: Core data for all claims.

**Day 38 – Run sequential online experiment (Part 2: tasks 101–200)**
- Task: Continue and complete the run. Save all logs.
- Why: Complete the learning curve data.

**Day 39 – Compute learning curve and overall ATS**
- Task: Plot ATS vs. task number. Fit a trend line. Compute final average ATS over last 50 tasks. Also compute success rate over time.
- Why: Primary result figure.

**Day 40 – Analyse failure cases**
- Task: For tasks where the system fails (incorrect test output), categorise the reason: DSL incompleteness, search depth insufficient, retrieval mis‑match, irreversible op causing backward inconsistency. Document examples.
- Why: Honest failure analysis strengthens the paper.

**Day 41 – Validate ATS with correlations**
- Task: On the logged data, compute Pearson correlation of ATS with search time, program length, and success. Create scatter plots.
- Why: Shows ATS is meaningful, not just a number.

**Day 42 – Iterate on DSL if necessary (one‑day buffer)**
- Task: If many failures are due to missing primitives, add 1–2 highly‑needed operations and re‑run a subset. Otherwise, proceed.
- Why: Flexibility to improve coverage.

---

### Week 7: Ablations & Genuine Transfer Experiment

**Day 43 – Ablation: Forward‑Only Verification**
- Task: Disable backward check (set BCR pass condition to forward‑only). Re‑run the online experiment on the same 200 tasks with memory enabled. Log ATS and success.
- Why: Shows the effect of bidirectional verification on transfer.

**Day 44 – Ablation: No Memory (solve from scratch)**
- Task: Disable memory; solve each task in isolation with bidirectional verification. Record success rates and search cost. (ATS = 0 by design, but can compare search effort).
- Why: Demonstrates that memory reduces search and enables transfer.

**Day 45 – Ablation: Random Memory**
- Task: Replace WL‑hash retrieval with random subtree selection (same number of subtrees retrieved). Run online experiment.
- Why: Proves that structured similarity (WL) is crucial, not just extra hints.

**Day 46 – Genuine Transfer Probe (design pairs)**
- Task: Identify 5–10 pairs of ARC tasks from the dataset that share an identifiable sub‑concept (e.g., “fill enclosed area”, “extract largest object”). Verify manually.
- Why: These pairs will be the testbed for the key experiment.

**Day 47 – Execute genuine transfer experiment**
- Task: For each pair, train on task A, store tree, delete program, then solve task B. Measure if reused subtree is sufficient for B’s success without that part being re‑searched.
- Why: The paper’s strongest evidence.

**Day 48 – Analyse transfer results & prepare figures**
- Task: For the genuine transfer probe, create a figure showing the subtree from A, the subgraph it matched in B, and the resulting solution. Compute ATS for those cases.
- Why: Visual evidence for the camera‑ready version.

**Day 49 – Compile all results into clear tables & plots**
- Task: Table of BCR, ATS, success rate for all ablations. Learning curve plot. Correlation plots. Genuine transfer example figure.
- Why: Ready for the paper.

---

### Week 8: Paper Writing and Submission Preparation

**Day 50 – Paper outline & introduction**
- Task: Draft the paper’s high‑level structure (abstract, intro, related work, method, experiments, conclusion). Write the introduction, clearly stating the one‑sentence contribution and the central hypothesis.
- Why: Sets the narrative.

**Day 51 – Related work section**
- Task: Using the literature review table, write a concise related work section highlighting prior symbolic ARC solvers, program induction, explainability, and why bidirectional verification + reusable trees is novel.
- Why: Positions the paper.

**Day 52 – Method section**
- Task: Describe scene graphs, DSL, beam search, bidirectional verification, explanation trees, abstraction memory, retrieval. Use precise definitions.
- Why: Core technical description.

**Day 53 – Experimental setup & results**
- Task: Detail dataset, metrics, ablation designs. Present all tables and figures. Summarise key findings (rising ATS, bidirectional pruning, genuine transfer successes).
- Why: Evidence section.

**Day 54 – Discussion & conclusion**
- Task: Interpret results, discuss limitations (DSL coverage, irreversible ops), and suggest future work. Restate how the findings support the hypothesis.
- Why: Ties everything together.

**Day 55 – Polish figures, check references, proofread**
- Task: Ensure all figures are publication‑quality (consistent fonts, colourblind‑friendly). Verify all references are correct. Proofread entire paper for clarity and grammar.
- Why: Professional presentation.

**Day 56 – Final check, format according to ARC Prize template, and submit**
- Task: Ensure the paper matches the required format (LaTeX/Word). Re‑run all experiments to confirm results are reproducible. Submit.
- Why: Ready for the competition.

---

This day‑wise plan ensures that the minimal core is built first, validated, and then layered with memory and transfer, leaving ample time for rigorous experiments and writing. The entire effort is focused on proving the single, falsifiable hypothesis. Good luck — you are ready to execute.
