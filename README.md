# Smart OS Resource Manager (smart_rm) & Control Center

[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg?style=flat-square&logo=c%2B%2B)](https://en.cppreference.com/w/cpp/17)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-green.svg?style=flat-square&logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-teal.svg?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20WSL%20Ubuntu-orange.svg?style=flat-square&logo=linux)](https://ubuntu.com/)
[![License](https://img.shields.io/badge/License-MIT-purple.svg?style=flat-square)](LICENSE)

An autonomous, multi-tier Operating System resource monitoring and policy-enforcement daemon coupled with a real-time Mission Control Web Dashboard. Built for Linux systems (Ubuntu / WSL) to continuously inspect misbehaving workloads, prevent system freezes, enforce scheduling fairness, and cleanly terminate stubborn processes without manual intervention.

---

## Table of Contents
1. [Overview](#overview)
2. [Key Capabilities](#key-capabilities)
3. [System Architecture](#system-architecture)
4. [Autonomous Escalation Pipeline](#autonomous-escalation-pipeline)
5. [Process Flowcharts](#process-flowcharts)
   - [Flowchart 1: End-to-End System Architecture](#flowchart-1-end-to-end-system-architecture)
   - [Flowchart 2: Autonomous Escalation Decision Flowchart](#flowchart-2-autonomous-escalation-decision-flowchart)
   - [Flowchart 3: Periodic 1-Second Monitoring Cycle](#flowchart-3-periodic-1-second-monitoring-cycle)
   - [Flowchart 4: Dashboard Telemetry & Zombie Process Reaping](#flowchart-4-dashboard-telemetry--zombie-process-reaping)
6. [Core Modules Breakdown](#core-modules-breakdown)
7. [Web Control Center Dashboard](#web-control-center-dashboard)
8. [Configuration Guide (manager.conf)](#configuration-guide-managerconf)
9. [Test & Simulation Suite](#test--simulation-suite)
10. [Quick Start & Run Instructions](#quick-start--run-instructions)
11. [Operating Systems Concepts Demonstrated](#operating-systems-concepts-demonstrated)

---

## Overview

Modern multi-tenant servers, development environments, and desktop workstations frequently experience resource exhaustion from infinite loops, runaway memory allocations, thread pool deadlocks, or unresponsive tasks. 

**Smart OS Resource Manager** operates as an intelligent background daemon that:
1. Samples the Linux `/proc` filesystem every second to calculate accurate per-process and system-wide CPU and Memory consumption.
2. Tracks process behavioral history (consecutive hot cycles, monotonic memory ascent).
3. Evaluates active metrics against configurable policies defined in `manager.conf`.
4. Executes autonomous, progressive signal escalations (`WARN` ➔ `RENICE` ➔ `PAUSE` via `SIGSTOP` ➔ `KILL` via `SIGTERM` ➔ `KILL-9` via `SIGKILL`).
5. Atomically exports system telemetry to `state.json` and records immutable audit logs in `manager.log`.
6. Provides an interactive, zero-external-network Web Control Center featuring live SVG radial gauges, Canvas timeline charts with causal event markers, a filterable process table, interactive escalation rules, in-browser configuration reloading (`SIGUSR1`), and stress-test simulation triggers.

---

## Key Capabilities

- **Autonomous Signal Escalation**: Progresses non-destructively before terminating processes.
- **Accurate CPU Ticks Delta**: Measures `/proc/[pid]/stat` `utime + stime` relative to system ticks across all online CPU cores.
- **Continuous Memory Leak Detection**: Tracks RSS memory trends over consecutive evaluation cycles to catch leaks before OOM (Out Of Memory) panic occurs.
- **Process Immunity / Whitelisting**: System-critical infrastructure (`systemd`, `init`, `sshd`, shells, desktop runners) is strictly shielded from de-prioritization or termination.
- **Grace Period Before SIGKILL**: Grants processes a configured grace window after `SIGTERM` to flush buffers and release file locks; stubborn processes masking `SIGTERM` are escalated to uncatchable `SIGKILL`.
- **Atomic State Serialization**: Writes updates to `.state.json.tmp` and executes atomic `rename()` so readers never encounter partial or corrupted JSON.
- **Runtime Configuration Hot-Reload**: Catches `SIGUSR1` to re-read `manager.conf` on the fly without stopping the daemon.
- **Clean Shutdown Recovery**: Intercepts `SIGINT`/`SIGTERM` to invoke `resumePaused()`, issuing `SIGCONT` to unfreeze any paused processes before exit.
- **Zombie Child Process Reaper**: Web dashboard backend automatically reaps defunct child processes via non-blocking `waitpid` polling, preventing zombie accumulation.
- **Zero-Dependency Mission Control UI**: 100% offline, vanilla ES6 modules with no external CDNs, built with glassmorphic styling, dark/light themes, and a presentation mode (`F`) for classroom projection.
- **Standalone Mock Mode (`MOCK=1`)**: Fully simulates OS workloads and manager escalations in-memory for testing on Windows or environments without root/Linux access.

---

## System Architecture

The project is structured into two decoupled, synergistic layers: the low-level **C++ Core Engine** (`smart_rm`) and the high-level **Web Dashboard Control Center** (`dashboard/`).

```
+-----------------------------------------------------------------------------------+
|                                  LINUX KERNEL                                     |
|   /proc/stat   |   /proc/meminfo   |   /proc/[pid]/stat   |   /proc/[pid]/statm   |
+-----------------------------------------------------------------------------------+
                                         |  (read telemetry)
                                         v
+-----------------------------------------------------------------------------------+
|                        SMART RESOURCE MANAGER (smart_rm)                          |
|                                                                                   |
|  +--------------------+     +---------------------+     +----------------------+  |
|  |  Process Scanner   | --> |    Policy Engine    | --> |    Action Module     |  |
|  |  (/proc inspection)|     | (thresholds & rules)|     | (signals & priority) |  |
|  +--------------------+     +---------------------+     +----------------------+  |
|            |                           |                            |             |
|            +---------------------------+----------------------------+             |
|                                        |                                          |
|            +---------------------------+----------------------------+             |
|            v                                                        v             |
|   [ state.json (atomic) ]                                    [ manager.log ]      |
|   (JSON snapshot every 1s)                                   (audit event trail)  |
+-----------------------------------------------------------------------------------+
             |                                                        |
             |  (HTTP Polling every 1s)                               |
             v                                                        v
+-----------------------------------------------------------------------------------+
|                    DASHBOARD BACKEND (Python / FastAPI)                           |
|                                                                                   |
|   - GET  /api/state       (Serves state.json + age + stale detection)             |
|   - GET  /api/log         (Parses & filters manager.log lines)                    |
|   - GET  /api/config      (Reads manager.conf)                                    |
|   - PUT  /api/config      (Validates & atomically rewrites manager.conf + SIGUSR1)|
|   - POST /api/demo/start  (Spawns controlled test workloads: yes, leak, stubborn) |
|   - POST /api/demo/stop   (Terminates test workloads & cleans process table)      |
|   - Background Reaper     (Daemon thread executing poll() & wait() on children)   |
+-----------------------------------------------------------------------------------+
                                         |
                                         |  (WebSocket / HTTP Fetch)
                                         v
+-----------------------------------------------------------------------------------+
|                     FRONTEND UI (HTML5 / Vanilla JS / CSS3)                       |
|                                                                                   |
|  - Radial Gauges (CPU & RAM)    - Live Timeline Chart with Escalation Markers     |
|  - Filterable Process Table     - Live Action Stream & Slide-in Toasts            |
|  - "How It Works" Ladder Card   - In-Browser Settings Drawer (manager.conf)       |
|  - Simulation Controls Panel    - Fullscreen Projector Presentation Mode (Key: F) |
+-----------------------------------------------------------------------------------+
```

---

## Autonomous Escalation Pipeline

When an unwhitelisted process exceeds configured resource limits, `smart_rm` escalates through progressive tiers:

```
[ Normal Operation (OK) ]
           |
           | Memory > mem_limit_mb
           v
+-----------------------+
|     1. WARN (Log)     | ----> Flagged in manager.log & telemetry snapshot
+-----------------------+
           |
           | CPU > cpu_limit for t_renice seconds
           v
+-----------------------+
|   2. RENICE (Nice 10) | ----> setpriority(PRIO_PROCESS, pid, nice_value)
+-----------------------+       CFS Scheduler slashes thread CPU execution slice
           |
           | Memory climbs continuously for leak_secs
           v
+-----------------------+
|   3. PAUSE (SIGSTOP)  | ----> Freezes process execution at kernel level;
+-----------------------+       Preserves memory state for diagnosis without crashing
           |
           | CPU > cpu_limit sustained for t_kill seconds
           v
+-----------------------+
|   4. KILL (SIGTERM)   | ----> Graceful termination (Signal 15);
+-----------------------+       Allows process signal handlers to flush & exit
           |
           | Process ignores SIGTERM after grace_cycles seconds
           v
+-----------------------+
|  5. KILL-9 (SIGKILL)  | ----> Uncatchable kernel termination (Signal 9);
+-----------------------+       Instantly reclaims address space and file descriptors
```

---

## Process Flowcharts

### Flowchart 1: End-to-End System Architecture

```mermaid
flowchart TD
    subgraph KernelSpace["Linux Kernel Space"]
        procfs["Virtual Filesystem (/proc)<br/>stat, statm, meminfo"]
        scheduler["CFS / EEVDF Scheduler"]
        sig["Kernel Signal Subsystem<br/>SIGSTOP, SIGTERM, SIGKILL, SIGCONT"]
    end

    subgraph Daemon["C++ Core Daemon: smart_rm"]
        scanner["Process Scanner<br/>(Reads /proc/[pid])"]
        policy["Policy Engine<br/>(Multi-tier rule tracker)"]
        action["Action Module<br/>(setpriority, kill)"]
        exporter["Atomic State Exporter<br/>(state.json.tmp -> state.json)"]
        logger["Log Module<br/>(manager.log)"]
        cfg_mod["Config Handler<br/>(SIGUSR1 listener -> manager.conf)"]
    end

    subgraph Storage["IPC & Storage Layer"]
        state_file[("state.json<br/>Live JSON Telemetry")]
        log_file[("manager.log<br/>Audit Event Log")]
        conf_file[("manager.conf<br/>Key-Value Configuration")]
    end

    subgraph Backend["Dashboard Backend: FastAPI server.py"]
        api_state["GET /api/state"]
        api_config["GET/PUT /api/config"]
        api_demo["POST /api/demo/start, stop"]
        reaper["Background Reaper Thread<br/>(proc.poll() once/sec)"]
    end

    subgraph Frontend["Mission Control UI: static/"]
        ui_gauges["SVG Radial Gauges<br/>(CPU % & RAM %)"]
        ui_timeline["Canvas Live Timeline<br/>(Action Marker Overlay)"]
        ui_table["Process Table<br/>(Status Pills, Sort, Filter)"]
        ui_feed["Live Event Feed<br/>(Toast Notifications)"]
        ui_drawer["Settings Drawer<br/>(Live Hot-Reload)"]
    end

    procfs -->|Read CPU ticks & RSS| scanner
    scanner -->|Parsed Process Vectors| policy
    policy -->|Threshold Escalation Trigger| action
    action -->|setpriority()| scheduler
    action -->|kill(pid, SIG*)| sig
    policy -->|Aggregated Events| logger
    logger -->|Append line| log_file
    policy -->|Snapshot State| exporter
    exporter -->|Atomic rename| state_file
    conf_file -->|Read on start & SIGUSR1| cfg_mod
    cfg_mod -->|Update thresholds| policy

    state_file -->|Poll 1Hz| api_state
    log_file -->|Read last N lines| api_state
    api_config -->|Rewrite manager.conf + kill(PID, SIGUSR1)| conf_file
    api_demo -->|Spawn yes, leak, stubborn| procfs
    reaper -->|poll() dead children| sig

    api_state -->|JSON telemetry| ui_gauges
    api_state -->|JSON telemetry| ui_timeline
    api_state -->|Top N rows| ui_table
    api_state -->|Events array| ui_feed
    ui_drawer -->|PUT updated config| api_config
```

---

### Flowchart 2: Autonomous Escalation Decision Flowchart

```mermaid
flowchart TD
    startNode(["Start Process Evaluation Cycle"]) --> checkPID{"Is Process PID &le; 1<br/>or Whitelisted in 'protected'?"}
    
    checkPID -- "Yes (Protected)" --> ignoreProc(["Skip Process<br/>(Never Renice/Pause/Kill)"])
    checkPID -- "No (Monitored)" --> trackProc["Lookup or Create Process Track Record<br/>Record lastMem, CPU ticks, consecutive hot count"]
    
    trackProc --> memCheck{"Is Process RSS &gt; memLimitMB?"}
    memCheck -- "Yes" --> triggerWarn["Issue ACT_WARN<br/>Log 'memory above limit'"]
    memCheck -- "No" --> leakCheck
    
    triggerWarn --> leakCheck{"Has Process Memory grown for<br/>&ge; leak_secs consecutive cycles?"}
    leakCheck -- "Yes" --> triggerPause["Issue ACT_PAUSE<br/>Send SIGSTOP (Freeze execution)<br/>Set Process State: T"]
    leakCheck -- "No" --> cpuCheck
    
    triggerPause --> cpuCheck{"Is Process CPU% &gt; cpu_limit?"}
    cpuCheck -- "No" --> resetHot["Reset hot cycle counter = 0"]
    cpuCheck -- "Yes" --> incHot["Increment hot counter (hot = hot + 1)"]
    
    incHot --> reniceCheck{"Is hot &ge; t_renice<br/>AND hot &lt; t_kill?"}
    reniceCheck -- "Yes" --> triggerRenice["Issue ACT_RENICE<br/>Call setpriority(PRIO_PROCESS, pid, nice_value)<br/>Lower scheduler scheduling priority"]
    reniceCheck -- "No" --> killCheck
    
    triggerRenice --> killCheck{"Is hot &ge; t_kill?"}
    killCheck -- "Yes" --> termCheck{"Has SIGTERM been sent?"}
    killCheck -- "No" --> stateExport
    resetHot --> stateExport
    
    termCheck -- "No" --> triggerKill["Issue ACT_KILL<br/>Send SIGTERM (Signal 15)<br/>Record actedAt = cycleNo"]
    termCheck -- "Yes (SIGTERM sent)" --> graceCheck{"Has (currentCycle - actedAt)<br/>&ge; grace_cycles?"}
    
    graceCheck -- "No (In Grace Period)" --> stateExport["Awaiting Graceful Exit..."]
    graceCheck -- "Yes (Process Stubborn)" --> triggerKill9["Issue KILL-9 Escalation<br/>Send SIGKILL (Signal 9)<br/>Unconditional Kernel Force Kill"]
    
    triggerKill --> stateExport
    triggerKill9 --> stateExport(["Update state.json & manager.log"])
```

---

### Flowchart 3: Periodic 1-Second Monitoring Cycle

```mermaid
sequenceDiagram
    autonumber
    participant Kernel as Linux Kernel (/proc)
    participant Core as smart_rm Daemon
    participant FS as Local Filesystem
    participant Web as Dashboard Server

    Note over Core: Begin Monitoring Cycle N
    Core->>Kernel: Read /proc/stat (Snapshot 1: system ticks t1)
    Core->>Kernel: Scan /proc/[pid]/stat & statm (Snapshot 1: proc ticks t1)
    
    Note over Core: Sleep exactly 1.0 second
    Core->>Core: this_thread::sleep_for(1s)
    
    Core->>Kernel: Read /proc/stat (Snapshot 2: system ticks t2)
    Core->>Kernel: Scan /proc/[pid]/stat & statm (Snapshot 2: proc ticks t2)
    
    Note over Core: Compute System & Process CPU %
    Core->>Core: dt = total_ticks_t2 - total_ticks_t1
    Core->>Core: proc_cpu% = 100.0 * cores * (proc_ticks_t2 - proc_ticks_t1) / dt
    
    loop For Every Active Process
        Core->>Core: evaluate(process) against rules
        opt Threshold Breached
            Core->>Kernel: Issue setpriority() / kill(SIG*)
            Core->>FS: Append event to manager.log
        end
    end
    
    Core->>Core: Prune terminated process tracking records
    Core->>Core: Sort processes: CPU% descending, RAM descending
    Core->>FS: Write JSON payload to state.json.tmp
    Core->>FS: Atomic rename(state.json.tmp, state.json)
    
    Web->>FS: Read state.json (Atomic, zero read locks)
    Web->>Web: Verify file age & stale status
    Note over Core: Cycle N Finished. Loop to Cycle N+1
```

---

### Flowchart 4: Dashboard Telemetry & Zombie Process Reaping

```mermaid
flowchart LR
    subgraph UI["Web Browser (Frontend)"]
        poll["1Hz Polling Loop<br/>fetch('/api/state')"]
        dom["DOM Updater<br/>Gauges, Sparklines, Table"]
        btn["Demo Buttons<br/>'Start CPU Hog', 'Stop'"]
    end

    subgraph Server["FastAPI Server (server.py)"]
        route_state["GET /api/state"]
        route_start["POST /api/demo/start"]
        route_stop["POST /api/demo/stop"]
        registry[("tracked_demo_processes<br/>Registry with Lock")]
        reaper["Background Daemon Reaper<br/>(Once per second loop)"]
    end

    subgraph OS["Operating System Subprocesses"]
        child["Demo Process<br/>(e.g., 'yes', './leak')"]
        zombie["Defunct Child (State Z)<br/>Killed by smart_rm"]
        reaped["Reaped / Cleaned<br/>Exit Status Collected"]
    end

    poll -->|HTTP GET| route_state
    route_state -->|Read atomic snapshot| dom
    btn -->|HTTP POST| route_start
    btn -->|HTTP POST| route_stop
    
    route_start -->|subprocess.Popen()| child
    route_start -->|Append PID to registry| registry
    
    child -->|Killed by smart_rm SIGTERM| zombie
    
    reaper -->|Iterates registry| registry
    reaper -->|Calls proc.poll()| zombie
    zombie -->|os.waitpid(WNOHANG) succeeds| reaped
    reaper -->|Removes finished PID| registry
    
    route_stop -->|Sends SIGKILL & proc.wait(3)| child
    route_stop -->|Clears registry| registry
```

---

## Core Modules Breakdown

| Module | Source File | Responsibilities | Key System Calls & APIs |
| :--- | :--- | :--- | :--- |
| **Process Scanner** | `process_scanner.cpp` | Discovers all active PIDs in `/proc`, parses process comm names, user and system CPU ticks, and calculates resident set size (RSS) in MB. | `/proc/[pid]/stat`, `/proc/[pid]/statm`, `sysconf(_SC_PAGESIZE)` |
| **Policy Engine** | `Policy_engine.cpp` | Tracks historic metrics across cycles, flags consecutive high CPU usage, detects memory ascent, and maps process metrics to actions. | Stateful tracking map `unordered_map<int, Track>` |
| **Action Module** | `Action_module.cpp` | Enforces policy decisions on targeted processes, adjusts scheduling priority, issues kernel signals, and verifies process ownership. | `setpriority(PRIO_PROCESS, pid, nice)`, `kill(pid, SIGSTOP/SIGTERM/SIGKILL)`, `getuid()` |
| **Config Loader** | `smart_rm_core.cpp` | Parses key-value configurations, strips comments, applies boundary validation, and handles runtime reloading via POSIX signals. | `signal(SIGUSR1, onUsr1)` |
| **State Exporter** | `smart_rm_core.cpp` | Serializes system summary, active thresholds, cumulative action counters, top N processes, and latest event queue into JSON. | Atomic write: `.state.json.tmp` ➔ `rename()` |
| **Stress Test Suite** | `leak.cpp`, `stubborn.cpp` | Simulates aggressive memory leaks and uncooperative tasks that catch and ignore `SIGTERM`. | `malloc()`, `memset()`, `signal(SIGTERM, SIG_IGN)` |
| **Control Center** | `dashboard/server.py` | Asynchronous REST API serving UI, handling demo processes, reaping zombies, and orchestrating IPC with `smart_rm`. | `FastAPI`, `asyncio`, `subprocess.Popen`, `proc.poll()`, `proc.wait()` |

---

## Web Control Center Dashboard

The frontend is an offline-capable, mission-control operations dashboard:

- **Hero Telemetry Gauges**: Dual circular SVG gauges rendering normalized System CPU% and Memory Utilization% with dynamic semantic threshold transitions (Green `<50%`, Amber `50-79%`, Red `&ge;80%`) alongside 120-sample Canvas sparklines and total/free memory readouts.
- **Live Event Timeline Chart**: Interactive 3-minute Canvas area chart visualizing CPU and Memory trends simultaneously, annotated with vertical colored milestone markers whenever `WARN`, `RENICE`, `PAUSE`, `KILL`, `KILL-9`, or `CONFIG` actions occur.
- **Top Processes Table**: Live tabular telemetry view with inline percentage fill bars, process states (`R` Running, `S` Sleeping, `T` Stopped/Paused, `Z` Zombie), nice priorities, RSS memory usage, and status badges (`ok`, `protected`, `warned`, `reniced`, `paused`, `killed`) featuring status change flash animations.
- **"How It Works" Ladder**: Interactive escalation pipeline card dynamically displaying current numeric thresholds from `manager.conf` with built-in tooltips detailing underlying OS concepts (Linux scheduler weights, `SIGSTOP` kernel freezing, `SIGTERM` vs `SIGKILL`, `/proc` parsing).
- **In-Browser Configuration Drawer**: Sliders and numerical inputs for all rules (`cpu_limit`, `mem_limit_mb`, `t_renice`, `t_kill`, `leak_secs`, `nice_value`, `grace_cycles`), dry-run mode toggle, and an editable chip list for protected processes that writes changes atomically and triggers `SIGUSR1`.
- **Integrated Demo Controls**: One-click triggers to spawn simulated test workloads (`yes`, `./leak`, `./stubborn`) and stop all active workloads with active PID tracking chips.
- **Audit Log Viewer**: In-browser log inspector with level filters (`ALL`, `WARN`, `RENICE`, `PAUSE`, `KILL`, `CONFIG`, `INFO`), real-time search, auto-scroll locking, and log export download.
- **Presentation Mode**: Fullscreen kiosk mode (press `F` or click the projector icon) with enlarged typography and high-contrast metrics designed for classroom or conference projectors.

---

## Configuration Guide (manager.conf)

The manager reads `manager.conf` from the working directory. Comments begin with `#`.

```ini
# Smart Resource Manager Configuration
# Updated via Control Center Dashboard

# Run in dry-run mode (1 = log actions only, 0 = enforce signals)
dry_run = 0

# CPU threshold percentage of one core (10.0 - 100.0)
cpu_limit = 70.0

# Memory threshold in MB (50.0 - 100000.0)
mem_limit_mb = 500.0

# Seconds of sustained high CPU before renicing (1 - 60)
t_renice = 5

# Seconds of sustained high CPU before sending SIGTERM (t_renice - 120)
t_kill = 10

# Seconds of continuous memory growth before pausing via SIGSTOP (2 - 120)
leak_secs = 10

# Target nice value for reniced processes (1 - 19)
nice_value = 10

# Grace cycles between SIGTERM and SIGKILL (1 - 30)
grace_cycles = 3

# Maximum rows in top processes table (3 - 50)
table_rows = 15

# Protected process names (comma-separated, never reniced/paused/killed)
protected = systemd, init, sshd, bash, zsh, sh, node, MainThread, SessionLeader
```

---

## Test & Simulation Suite

The project includes test binaries to verify each escalation tier:

1. **CPU Hog (`yes`)**:
   - Generates 100% single-core load.
   - Triggers: `WARN` (cycle 1-4) ➔ `RENICE` to nice 10 (cycle 5) ➔ `KILL` via `SIGTERM` (cycle 10).
2. **Memory Leak (`leak.cpp`)**:
   - Allocates 2 MB every second and touches the memory via `memset()` to force physical RSS allocation.
   - Triggers: `WARN` on threshold breach ➔ `PAUSE` via `SIGSTOP` after `leak_secs` continuous growth cycles.
3. **Stubborn Process (`stubborn.cpp`)**:
   - Burns CPU while executing `signal(SIGTERM, SIG_IGN)` to trap and ignore termination requests.
   - Triggers: `WARN` ➔ `RENICE` ➔ `KILL` (SIGTERM ignored) ➔ `KILL-9` (`SIGKILL` uncatchable termination) after `grace_cycles`.
4. **Automated Shell Stress Suite (`stress_test.sh`)**:
   - Executes all three failure patterns sequentially to observe autonomous recovery.

---

## Quick Start & Run Instructions

### 1. Compile C++ Core (Linux / WSL Ubuntu)

Ensure `g++` (supporting C++17) is installed:
```bash
sudo apt update && sudo apt install -y build-essential

# Compile the core daemon and test helpers
g++ -std=c++17 -O2 smart_rm_core.cpp -o smart_rm
g++ -std=c++17 -O2 leak.cpp -o leak
g++ -std=c++17 -O2 stubborn.cpp -o stubborn
```

### 2. Launch the Manager Daemon

```bash
# Run in live mode (requires standard user privileges to manage user processes)
./smart_rm

# Or run with a custom configuration file
./smart_rm manager.conf
```

### 3. Launch the Web Control Center Dashboard

#### Option A: Real Mode (Linux / WSL alongside smart_rm)
```bash
cd dashboard

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start dashboard server
uvicorn server:app --host 127.0.0.1 --port 8000
```
Open **`http://127.0.0.1:8000`** in your browser.

#### Option B: Standalone Mock Mode (Windows / Offline Development)
On Windows or systems without Linux `/proc`, start the dashboard in simulated mode:

```powershell
# In Windows PowerShell:
$env:MOCK="1"
uvicorn server:app --host 127.0.0.1 --port 8000
```
*In Mock Mode, the server generates simulated telemetry, noise, CPU hogs, memory leaks, and escalation cycles completely in memory.*

---

## Operating Systems Concepts Demonstrated

1. **Virtual Filesystem Introspection (`/proc`)**:
   - Parsing pseudo-files (`/proc/stat`, `/proc/meminfo`, `/proc/[pid]/stat`, `/proc/[pid]/statm`) to extract raw kernel process counters without heavy library dependencies.
2. **Linux CFS Scheduling & Nice Priority**:
   - Using `setpriority(PRIO_PROCESS, pid, nice_value)` to modify thread scheduling weights in the Completely Fair Scheduler (CFS), dynamically reducing CPU time slices allocated to resource-intensive tasks.
3. **POSIX Signal Semantics**:
   - `SIGSTOP`: Kernel-level execution suspension without termination (process state `T`).
   - `SIGCONT`: Execution resumption from suspended state.
   - `SIGTERM` (Signal 15): Cooperative software termination request allowing cleanup handlers.
   - `SIGKILL` (Signal 9): Non-catchable, non-ignorable kernel termination directly clearing process address space.
   - `SIGUSR1`: Asynchronous user-defined signal employed for configuration hot-reloading.
4. **Process Concurrency & Zombie Lifecycle Management**:
   - Preventing defunct (`<defunct>`) process accumulation by having the dashboard backend continuously reap terminated child processes using non-blocking `waitpid(pid, WNOHANG)`.
5. **Atomic File I/O & Race Condition Prevention**:
   - Writing telemetry to temporary swap files followed by POSIX `rename()` to guarantee atomic state delivery to concurrent web readers.
