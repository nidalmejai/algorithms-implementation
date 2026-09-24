# 🚀 DSA in Action: Real-World Problem Solving

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

## 📖 Overview

This repository is dedicated to **bridging the gap between theoretical Computer Science and practical engineering**.

Instead of merely implementing textbook Data Structures and Algorithms (DSA) in isolation, this project focuses on **solving concrete, real-life problems** across various domains. Every piece of code here is written to tackle a specific, tangible scenario—from optimizing delivery routes to building smart recommendation engines.

## 🌐 Multi-Language Support

- **Primary Language**: TypeScript / JavaScript (Node.js environment).
- **Secondary Language**: Python is fully supported and welcome!
- All implementations are organized by language to keep things clean and interoperable.

## 🎯 Key Problem Categories

We categorize our implementations based on the real-world domains they solve:

| Category                           | Real-Life Scenarios                                                                        |
| :--------------------------------- | :----------------------------------------------------------------------------------------- |
| **🗺️ Pathfinding & Navigation**    | GPS shortest paths, network packet routing, maze solving for robotics.                     |
| **📊 Resource Allocation**         | Task scheduling on servers, Knapsack optimization in logistics, budget allocation.         |
| **🔍 Search & Recommendation**     | Autocomplete (Trie), search engine indexing (Inverted Index), content-based filtering.     |
| **📈 Data Processing & Analytics** | Real-time leaderboards (Heaps), stock market trend analysis, data deduplication (Hashing). |
| **🗃️ Memory & Cache Management**   | Browser back/forward (Stacks), LRU Cache for databases, memory pooling.                    |
| **🔒 Security & Compression**      | File compression (Huffman Coding), checksums for data integrity.                           |

## 🛠️ Tech Stack

- **TypeScript/JavaScript**: `ES2022+`, `Node.js v18+`, `ts-node` / `bun` for execution.
- **Python**: `Python 3.8+`, standard library only (or minimal dependencies like `pytest`).
- **Testing**: `Jest` / `Mocha` for TS/JS, `pytest` for Python.
- **Linting**: `ESLint` + `Prettier` for TS/JS, `Black` + `Flake8` for Python.

## 📁 Repository Structure

The repository is organized by **language** first, then by **algorithmic paradigm**, and finally by **real-world scenario**. For exemple:

```plaintext
.
├── typescript/
│   ├── graphs/
│   │   ├── navigation/
│   │   │   └── dijkstra_gps.ts        # GPS shortest path with traffic weights
│   │   └── social_network/
│   │       └── friend_suggestion.ts   # BFS/DFS for degrees of separation
│   ├── trees/
│   │   ├── filesystem/
│   │   │   └── directory_tree.ts      # Simulating OS file structures
│   │   └── autocomplete/
│   │       └── trie_engine.ts         # Predictive text using Trie
│   ├── dynamic_programming/
│   │   ├── logistics/
│   │   │   └── knapsack_cargo.ts      # Maximizing cargo load value
│   │   └── finance/
│   │       └── stock_profit.ts        # Maximizing profit (Kadane's algo)
│   ├── caches/
│   │   ├── browser/
│   │   │   └── lru_cache.ts           # LRU Cache for browser history
│   │   └── database/
│   │       └── redis_style_ttl.ts     # TTL cache implementation
│   ├── utils/
│   │   └── data_generators.ts
│   └── tests/
│       └── test_scenarios.spec.ts
│
├── python/                            # Secondary language (fully welcome)
│   ├── graphs/
│   │   └── navigation/
│   │       └── dijkstra_gps.py        # Same problem, Python implementation
│   ├── dynamic_programming/
│   │   └── logistics/
│   │       └── knapsack_cargo.py
│   ├── sorting_searching/
│   │   └── databases/
│   │       └── external_merge_sort.py # Sorting large files (Python specific)
│   └── tests/
│       └── test_scenarios.py
│
├── shared/                            # Cross-language problem statements & data
│   ├── problem_specs/                 # Markdown specs for each scenario
│   └── sample_datasets/               # JSON/CSV files used by both languages
│
├── package.json                       # Node.js dependencies & scripts
├── tsconfig.json                      # TypeScript configuration
├── requirements.txt                   # Python dependencies (optional)
├── .eslintrc.js
├── .prettierrc
├── .python-version
└── README.md
```
