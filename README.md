# 🌌 Guardians of the Galaxy

> Intergalactic route management system for the Guardians of the Galaxy team.  
> **Data Structures II** project — galaxy modeling, optimal routes, and minimum spanning tree.

---

## 📖 Description

The galaxy is a complex network of billions of stars, planets, and nebulae interconnected in a web that defies understanding. Like a mythological labyrinth, the universe was not designed to confuse us, but its immensity and intertwined routes make it a challenge for any explorer.

The Guardians of the Galaxy are a team of heroes specialized in resolving intergalactic and internal conflicts across the different planets that make up the cosmos. Transport between different points is a constant in their daily lives. To optimize arrival time between stellar systems, the captain has ordered the development of a computational system that models all possible routes, determines the most efficient connections, and manages travel and intergalactic route records.

This project implements a **C++** system that:

- 🌐 Consumes galaxy information from an external API (JSON)
- 🕸️ Models the galaxy as a graph (adjacency lists)
- 🔍 Finds the lowest-cost route between two galaxies (Dijkstra)
- 🌲 Builds a low-cost galactic network using a modified Kruskal algorithm
- 📓 Records routes visited by ships in auxiliary structures
- 💾 Saves results and configurations to output files
- 🖥️ Menu-based interface with section navigation and CRUD per entity
- 🎵 Plays welcome audio at startup (`Guardianes.wav`)

---

## 🚀 Features

| Feature | Description |
|---------|-------------|
| 🔗 Galaxy Graph | Nodes = galaxies, edges = travel routes with cost |
| 🛤️ Dijkstra | Lowest-cost route between two galaxies |
| 🌳 Modified Kruskal | Minimum spanning tree with edges in random order |
| 🔗 Union-Find | Disjoint-set structure for Kruskal |
| 📊 CRUD | Full management of galaxies, ships, routes, and travels |
| 💾 Reports | Shortest routes file, optimized tree file, and statistics |
| 📡 API | REST endpoint consumption in JSON with `libcurl` |
| 🎵 Audio | Welcome sound on program startup |

---

## 🛠️ Technologies

- **Language:** C++17
- **Compiler:** GCC (MinGW-w64 / MSYS2)
- **Networking:** libcurl (HTTP requests to external API)
- **Build:** GNU Make
- **OS:** Windows (binary `galaxias.exe`)

---

## 📦 Project Structure

```
Ed-Protecto-2/
├── include/             # Header files (.h)
│   ├── api_client.h     # Galactic API client
│   ├── graph.h          # Graph structure
│   ├── dijkstra.h       # Dijkstra algorithm
│   ├── kruskal.h        # Modified Kruskal
│   ├── union_find.h     # Disjoint sets
│   ├── entities.h       # Domain entities
│   ├── menu.h           # User menu
│   ├── file_io.h        # File input/output
│   └── ...              # more headers
├── src/                 # Source files (.cpp)
│   └── main.cpp         # Entry point
├── output/              # Generated output files
├── Guardianes.wav       # Welcome audio
├── Proyecto__2_ED.pdf   # External project documentation
├── Makefile             # Build instructions
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Compilation

### Requirements

1. [MSYS2](https://www.msys2.org/) with MinGW-w64 installed.
2. `make` and `g++` available in PATH.
3. `libcurl` development files (headers and static libraries).

### Compile

From the project root:

```bash
# Build the project
make

# Run the program
./galaxias.exe

# Clean compiled files
make clean
```

The resulting binary is `galaxias.exe`.

> 💡 The `Makefile` is configured for MinGW-w64 at `C:/msys64/mingw64`. If your installation path is different, edit the `CXX` and `LDFLAGS` variables in the `Makefile`.

---

## 🧠 Algorithms Implemented

### 🌳 Modified Kruskal — Low-Cost Galactic Tree

A randomized version of Kruskal's algorithm:

1. Consumes the `/grafo/kruskal` endpoint which delivers edges in random order.
2. Creates a disjoint set for each node (galaxy).
3. Iterates through the arc list: if it connects two different sets, add it to the resulting graph and merge the sets.
4. The result is a spanning tree connecting all galaxies with reduced cost.

### 🛤️ Dijkstra — Lowest-Cost Route

Given a source galaxy, calculates the lowest travel time route to any other galaxy in the graph.

---

## 📡 API — Endpoints

Consumes the mock API at: `https://galaxias-mock-api.onrender.com/`

Information is delivered in JSON format and consumed with `libcurl`.

| Endpoint | Description |
|----------|-------------|
| `/grafo` | Galaxy graph structure |
| `/grafo/kruskal` | Edges in random order for Kruskal |

---

## 📋 Recorded Information

- Galaxy name and code
- X, Y, Z coordinates
- Travel costs between galaxies (travel duration time)
- Record of used routes
- Registered ships and their travel history
- Validation to prevent duplicate data entry

---

## 🖥️ User Interface

- General navigation menu by sections
- CRUD submenus for each entity
- Clear messages to the end user for every operation (e.g., `"Data already inserted"`)

---

## 👥 Authors

- José Pablo Barrantes
- Santiago Eloy Céspedes Mora
- Jorge Daniel Ulate Mora

---

## 📄 Documentation

Includes `Proyecto__2_ED.pdf` with the external project documentation (cover page, problem description and justification, proposed solution, results analysis, conclusions, and bibliography).

---

## 📜 License

This project was submitted as part of a Data Structures course.

---

> Made with ❤️ and ☕ by the Guardians of the Galaxy RRA.
