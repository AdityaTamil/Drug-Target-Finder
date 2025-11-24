# Drug-Target-Finder

The project combines graph theory with biological systems, to reveal how drugs interact in complex networks of molecular pathways and determines the most significant proteins in the networks.

---

# DrugTargetFinder – Pathway Search in Biological Networks

## A Graph-Theoretic Approach to Drug–Protein Interaction Analysis

### Overview

DrugTargetFinder is a computational system designed to analyze biological protein–protein interaction (PPI) networks and determine how a drug’s target protein influences downstream molecular pathways.
By combining biological insights with graph algorithms and efficient data structures, this project provides a scalable framework for network traversal, pathway discovery, and identification of biologically important proteins.

---

## DrugTargetFinder Report

### Team Members

- Aditya T – 106124011
- Harshavardhan Devarakonda Achari – 106124031
- Chebrolu Bhuvan – 106124029

---

## Objective

DrugTargetFinder aims to:

- **Model biological pathways using graphs**, where proteins are nodes and interactions form directed/weighted edges.
- **Use Hash Tables** for fast O(1) mapping between drugs and their target proteins.
- **Apply graph algorithms** such as:
  - **BFS** – To explore pathways and find reachable proteins.
  - **Dijkstra’s Algorithm** – To identify optimal or strongest pathways.
  - **Topological Sorting** – To determine activation order in pathway cascades.
- **Validate the network using the Havel–Hakimi algorithm** to ensure degree sequence corresponds to a realizable biological graph.
- **Use Betweenness Centrality** to identify major “hub” proteins that serve as critical regulators.

---

## Biological Motivation

Drugs rarely act in isolation. While designed to bind specific proteins, their influence propagates throughout complex molecular systems. Tracing these interactions manually is extremely difficult because:

- PPI networks are highly interconnected and non-linear.
- A single protein may participate in multiple pathways.
- Biological effects cascade through multiple reactions.

*Graph theory provides an ideal mathematical framework to efficiently model and study these interactions.*

---

## Why Manual Mapping Fails

- Networks contain hundreds of proteins and interactions.
- Manual tracing is error-prone and time-consuming.
- Graph algorithms provide consistency, efficiency, and biological interpretability.

---

## Need & Significance

| Biological Challenge                    | Computational Solution            |
| --------------------------------------- | --------------------------------- |
| Tracing drug influence across pathways  | BFS / DFS                        |
| Identifying most efficient pathways     | Dijkstra’s Algorithm             |
| Determining sequence of protein activation | Topological Sort                |
| Validating PPI network structure        | Havel–Hakimi Algorithm           |
| Identifying influential proteins        | Betweenness Centrality           |

---

## System Architecture

1. **Graph-Based Biological Model**
   - Nodes → Proteins
   - Edges → Directed biochemical interactions
   - Weights → Interaction strength / affinity

2. **Data Structures**
   - Adjacency List for efficient PPI network representation
   - Hash Map for instant drug → target lookup

3. **Algorithms Integrated**
   - BFS – Pathway traversal
   - Dijkstra – Optimal path identification
   - Topological Sorting – Activation order inference
   - Havel–Hakimi – Graphical validity check
   - Betweenness Centrality – Hub protein detection

4. **Visualization**
   - Cytoscape.js used to create an interactive UI for PPI network visualization.

5. **Scalability**
   - Graph structures ensure smooth handling of large biological datasets with hundreds or thousands of interactions.

---

## Key Outcomes

- Efficient identification of drug-influenced network regions.
- Discovery of shortest or strongest biological pathways.
- Analysis of network stability through degree-sequence verification.
- Identification of critical proteins with major regulatory roles.
- A visually intuitive representation of complex biological systems.
