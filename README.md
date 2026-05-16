# Chrono Rift
### Multi-Process Tactical RPG — CS 2006 Operating Systems Project

A turn-based tactical RPG built entirely on OS-level concurrency primitives. Three independent processes communicate exclusively through POSIX shared memory — no pipes, no sockets. The game pits a human-controlled party against a pool of computer-controlled enemies in a combat loop governed by real semaphores, pthreads, and UNIX signals.

**Win condition:** Defeat 10 enemies before all player characters are eliminated.

---

## Tech Stack

| Layer | Details |
|---|---|
| Language | C++17 |
| Graphics | SFML |
| IPC | POSIX Shared Memory (`shm_open` / `mmap`) |
| Synchronisation | Unnamed POSIX Semaphores (`sem_init`, `pshared=1`) |
| Threading | POSIX Threads (pthreads) |
| Signals | SIGUSR1, SIGALRM, SIGSTOP, SIGCONT, SIGTERM |
| Build | Makefile |
| Environment | Docker (Ubuntu 22.04) |

---

## Architecture

The game runs as **three independent processes**:

| Process | Binary | Responsibility |
|---|---|---|
| **Game Arbiter** | `bin/arbiter` | Central authority — owns the scheduling loop, applies all actions, manages shared memory lifetime |
| **Human Interfacing Process (HIP)** | `bin/hip` | Captures player input, spawns one pthread per player character, hosts the SFML rendering thread |
| **Automated Strategic Process (ASP)** | `bin/asp` | Manages all NPC enemies, spawns one pthread per active enemy |

All state lives in a single `GameState` struct memory-mapped via shared memory. No module duplicates state.

---

## OS Concepts Implemented

- **Multi-Process Architecture** — Three isolated processes with separate virtual address spaces
- **POSIX Shared Memory** — Single shared `GameState` struct accessible by all three processes
- **Unnamed Semaphores** — All sync primitives (`state_lock`, `turn_sem[]`, `action_ready`, etc.) live inside shared memory with `pshared=1`
- **POSIX Threads** — HIP spawns one thread per player; ASP spawns one thread per active enemy; Arbiter hosts a deadlock-detector thread
- **Signal Handling** — SIGUSR1 (stun), SIGALRM (NPC timeout + Ultimate countdown), SIGSTOP/SIGCONT (Ultimate pause), SIGTERM (graceful shutdown)
- **Deadlock Detection** — Wait-for graph cycle detection running on a background thread every 500ms, with forced artifact release on detection
- **Turnaround Analysis** — Every committed turn is logged to `turnaround.csv` with predicted vs actual arrival times

---

## Game Features

- Up to 4 player characters vs a pool of 9 enemies
- **Stamina-based scheduling** — entities act based on speed; faster entities get more turns
- **Actions:** Strike, Exhaust, Heal, Skip, Use Weapon, Swap Inventory, Ultimate Ability, Quit
- **Stun mechanic** — delivered via SIGUSR1 asynchronously
- **Ultimate Ability** — freezes all enemies via SIGSTOP for 10 seconds
- **Artifact system** — Solar Core, Lunar Blade, Eclipse Relic with exclusive locking
- **Inventory allocator** — 20-slot primary inventory + 40-slot Long-Term Storage, first-fit contiguous allocation with minimal-eviction swap-out
- **NPC turn timeout** — 3-second SIGALRM safety valve prevents blocking
- **SFML GUI** — animated sprites, HP/stamina bars, action menu, inventory overlay, scrolling action log

---

## Project Structure

```
├── arbiter/          # Game Arbiter — scheduler, artifacts, signals
├── asp/              # Automated Strategic Process — NPC threads
├── hip/              # Human Interfacing Process — input, renderer, player threads
├── common/           # Shared headers — game_state, inventory, weapons, constants
├── bin/              # Compiled binaries
├── Makefile
├── Dockerfile
├── run_mp.sh         # Launch script for all three processes
└── turnaround.csv    # Scheduling analysis output
```

---

## How to Run

### Using Docker (recommended)

```bash
docker build -t chrono-rift .
docker run -it chrono-rift
```

### Using the launch script (Ubuntu 22.04 with SFML installed)

```bash
make
./run_mp.sh
```

Or manually:

```bash
make && ./bin/arbiter & ./bin/asp & ./bin/hip
```

---


*CS 2006 Operating Systems — FAST-NUCES, Spring 2026*
