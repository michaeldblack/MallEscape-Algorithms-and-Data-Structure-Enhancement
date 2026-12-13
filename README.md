# Mall Escape — Algorithms & Data Structures Enhancement (CS 499 Capstone)

This repository contains the **Algorithms and Data Structures** milestone enhancement of the *Mall Escape* text adventure game, building upon the database-backed Flask application by introducing graph-based pathfinding, structured RPG combat/progression systems, and automated unit testing.

## Key Enhancements
* **Graph Navigation & Shortest-Path Traversal:** Modeled the mall layout as a directed graph with breadth-first search (BFS) pathfinding (`find_shortest_path`) so players can query optimal routes between rooms and navigate dynamically.
* **Data-Driven World & Entity Structures:** Structured room graphs, items, enemies, and spells in external JSON datasets (`data/`) loaded into relational models (`models.py`, `seed.py`), separating game data from algorithmic logic.
* **Turn-Based Combat & Spell Progression Algorithms:** Implemented stat-scaled combat resolution, experience/leveling thresholds, mana management, and spellcasting mechanics in `app.py`.
* **Automated Test Suite:** Added unit and integration tests (`test_game.py`) validating movement, pathfinding, inventory management, combat outcomes, and spellcasting rules.

## Project Structure
* `app.py` — Flask web routes, session state, graph pathfinding, and combat/spell game loop
* `models.py` — SQLAlchemy relational database models (`User`, `Player`, `WorldState`, etc.)
* `seed.py` — Database initialization and JSON world/entity seeding script
* `data/` — JSON definitions for rooms, items, enemies, and spells
* `test_game.py` — Automated pytest/unittest suite verifying core algorithms and game rules
* `mall.py`, `player.py`, `room.py`, `textbasedgame.py` — Legacy CLI game modules preserved alongside the web architecture

## How to Run
Requires Python 3 and the packages in `requirements.txt`:

1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt