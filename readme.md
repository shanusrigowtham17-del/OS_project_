# Zombie Process Detection and Management System (C / Linux)

## Overview

A Linux systems programming project written in **C** that demonstrates how zombie processes are formed, detected via the Linux `/proc` virtual filesystem, and properly reaped using POSIX system calls (`fork()`, `exit()`, `getpid()`, and `waitpid()`) with zero external libraries.

## Problem Statement

When a child process terminates in Linux, its exit status remains in the kernel process table until the parent collects it. Until reaped, the child stays in the `Z` (zombie) state. Accumulating un-reaped zombies can exhaust process-table entries and prevent new processes from being spawned.

## How It Works

1. The parent spawns five child processes via `fork()`.
2. Each child prints its PID and exits immediately with `exit(0)`.
3. The parent pauses briefly (`sleep(2)`) without reaping, allowing terminated children to enter the zombie (`Z`) state.
4. The program inspects `/proc/<PID>/stat` for each child PID and counts every process reporting state `Z`.
5. The parent calls `waitpid()` across all child PIDs to collect exit statuses and clear the process table entries.

## OS & Linux Concepts Applied

| Concept | Implementation |
| --- | --- |
| Process Creation & Termination | `fork()`, `exit()`, `getpid()` |
| Kernel Process State Inspection | Parsing `/proc/<PID>/stat` for state `Z` |
| Process Reaping & Synchronization | `waitpid()` cleanup loop |
| Unbuffered Output Diagnostics | `setbuf(stdout, NULL)` |

## Tech Stack

- **Language:** C (Standard C & POSIX headers)
- **OS:** Linux (Ubuntu / Debian)
- **Compiler:** GCC

## Build & Run (Linux)

```bash
gcc main.c -o zombie
./zombie
```

## Sample Output

```text
ZOMBIE PROCESSES
child process 1: PID = 2101
child process 2: PID = 2102
child process 3: PID = 2103
child process 4: PID = 2104
child process 5: PID = 2105
checking for zombie proceses
zombie proceses found: PID 2101
zombie proceses found: PID 2102
zombie proceses found: PID 2103
zombie proceses found: PID 2104
zombie proceses found: PID 2105
total zombie processes found are: 5
cleaning all of them
cleaning process has been completed!
```

## Repository Contents

- `main.c` — C implementation of child creation, `/proc` zombie detection, and `waitpid()` reaping
- `OS Project Report.pdf` — Detailed technical report and observations
