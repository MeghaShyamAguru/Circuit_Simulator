# ⚡ DC Circuit Simulator

An interactive **DC Circuit Simulation and Analysis Tool** built using graph theory and symbolic computation.
This project allows users to model electrical circuits and visualize **branch currents and voltages over time**.

---

## Features

* 📊 Graph-based circuit representation
* 🔗 Minimum Spanning Tree (MST) based analysis
* 🔄 Tie-set and Cut-set matrix formulation
* 🧮 Symbolic computation using Laplace transforms
* 📈 Time-domain visualization of currents and voltages
* 🌐 Interactive UI built with Streamlit

---

## Live Demo

👉 https://blank-app-igpqlv707mf.streamlit.app/

---

## Core Working

The circuit is modeled as a **directed graph**, where:

* Nodes represent circuit junctions
* Edges represent components (resistors, sources, etc.)

### The simulation follows these steps:

1. Construct the **Minimum Spanning Tree (MST)** of the circuit graph
2. Number edges (tree edges + link edges)
3. Form:

   * Tie-set matrix (current relations)
   * Cut-set matrix (voltage relations)
4. Solve circuit equations in the **Laplace domain**
5. Convert results to **time domain**
6. Plot current and voltage waveforms

---

## ⚙️ Tech Stack

* Python
* Streamlit
* NetworkX (graph handling)
* NumPy
* SymPy (symbolic math)
* Matplotlib

---

##  Installation & Setup

### 1. Install dependencies

```bash
pip install networkx numpy matplotlib sympy streamlit
```

---

### 2. Run the application

```bash
streamlit run streamlit_app.py
```

---

## Key Concepts Used

* Graph Theory (MST, directed graphs)
* Network Analysis (Tie-set & Cut-set methods)
* Laplace Transform
* Symbolic computation

---

## Notes

* This project demonstrates how **electrical circuits can be analyzed using graph-based methods**.
* The implementation focuses on clarity of concepts along with interactive visualization.

---

