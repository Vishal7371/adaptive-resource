# SYSTEM ARCHITECTURE — Adaptive Resource Allocation System

## 1. Project Overview

The Adaptive Resource Allocation System is an intelligent system that monitors
CPU and Memory usage in real-time and dynamically optimizes system performance.
It demonstrates how a modern operating system manages resources efficiently using
adaptive techniques, prediction, and anomaly detection.

The project has two interfaces:
- Web Dashboard (Streamlit + Plotly) — Full-featured, browser-based
- Desktop GUI (Tkinter + Matplotlib) — Lightweight, offline-capable

---

## 2. Project Structure

```
ADAPTIVE-RESOURCE-ALLOCATION/
│
├── docs/
│   └── architecture.md              # This file — full system documentation
│
├── src/
│   ├── desktop_app/                  # Tkinter-based desktop version
│   │   ├── main.py                   # Entry point — creates Tk window
│   │   ├── dashboard.py              # GUI layout, progress bars, graphs, update loop
│   │   ├── monitor.py                # Reads CPU/Memory using psutil
│   │   └── allocator.py              # Adjusts process priorities dynamically
│   │                                                 
│   └── web_app/                      # Streamlit-based web version (primary)
│       ├── main.py                   # Full dashboard (authentication, metrics, charts,
│       │                             #   alerts, anomaly detection, process manager)
│       ├── monitor.py                # CPU/Memory data collection with circular buffer
│       ├── predictor.py              # ML-based CPU prediction (Linear Regression)
│       ├── adaptive_logic.py         # Adaptive reallocation + priority aging logic
│       ├── utils.py                  # Auto priority adjustment utility
│       ├── stress.py                 # CPU stress test script
│       └── users.json                # Login credentials (admin/user accounts)
│
├── requirements.txt                  # Python dependencies
└── README.md                         # Project documentation
```

---

## 3. System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SYSTEM HARDWARE                              │
│                     (CPU + RAM + Processes)                         │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     MONITORING LAYER                                │
│                                                                     │
│   psutil library reads:                                             │
│   • CPU usage %          → psutil.cpu_percent()                     │
│   • Memory usage %       → psutil.virtual_memory().percent          │
│   • Process list         → psutil.process_iter()                    │
│   • Process details      → PID, name, CPU%, memory%, status        │
│                                                                     │
│   Files: monitor.py, main.py                                        │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     DATA STORAGE LAYER                              │
│                                                                     │
│   • CPU history  → stored in deque(maxlen=50) or list[-60:]         │
│   • Memory history → same circular buffer approach                  │
│   • Circular buffer auto-removes oldest data when full              │
│   • Keeps ~3 minutes of historical data                             │
│                                                                     │
│   Files: monitor.py (deque), main.py (session_state lists)          │
└──────────┬──────────────┬───────────────┬───────────────────────────┘
           │              │               │
           ▼              ▼               ▼
┌────────────────┐ ┌──────────────┐ ┌─────────────────────┐
│ ANOMALY        │ │ PREDICTION   │ │ ADAPTIVE LOGIC      │
│ DETECTION      │ │ ENGINE       │ │                     │
│                │ │              │ │ • CPU > 80%:        │
│ Z-Score method:│ │ Linear       │ │   reallocate CPU    │
│ if cpu > μ+2σ  │ │ Regression   │ │ • Memory overload:  │
│ → anomaly      │ │ (sklearn)    │ │   suspend lowest    │
│                │ │              │ │   priority process  │
│ μ = mean       │ │ Predicts     │ │ • Priority aging:   │
│ σ = std dev    │ │ next 10      │ │   priority += 1     │
│                │ │ CPU values   │ │   (prevent          │
│ File: main.py  │ │              │ │    starvation)      │
│                │ │ File:        │ │                     │
│                │ │ predictor.py │ │ Files:              │
│                │ │              │ │ adaptive_logic.py   │
│                │ │              │ │ utils.py            │
└───────┬────────┘ └──────┬───────┘ └──────────┬──────────┘
        │                 │                    │
        ▼                 ▼                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                              │
│                                                                     │
│   Web Dashboard (Streamlit):                                        │
│   ├── Login Page (authentication via users.json)                    │
│   ├── Metric Cards (CPU%, Memory%, Health Score, Task Count)        │
│   ├── Alert System (status, anomaly, prediction alerts)             │
│   ├── Real-Time Charts (Plotly interactive graphs)                  │
│   ├── Health Gauge (SVG semi-circle)                                │
│   ├── Recommendation Engine (context-aware suggestions)             │
│   └── Process Manager (Kill / Stop / Start / Boost)                 │
│                                                                     │
│   Desktop GUI (Tkinter):                                            │
│   ├── Progress Bars (CPU, Memory)                                   │
│   ├── Process List (text display)                                   │
│   └── Matplotlib Graphs (CPU/Memory history)                        │
│                                                                     │
│   Files: main.py (web), dashboard.py (desktop)                      │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     USER INTERACTION LAYER                          │
│                                                                     │
│   User can perform:                                                 │
│   • Kill Process    → proc.terminate()  → sends SIGTERM             │
│   • Stop Process    → proc.suspend()    → sends SIGSTOP (pause)     │
│   • Start Process   → proc.resume()     → sends SIGCONT (resume)    │
│   • Boost Priority  → proc.nice(-10)    → higher scheduling priority│
│   • Filter/Search processes by name                                 │
│   • Adjust CPU alert threshold (slider)                             │
│   • Toggle auto-optimization on/off                                 │
│                                                                     │
│   File: main.py (web), dashboard.py (desktop)                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 4. Module Descriptions

### 4.1 Process Module (Conceptual)

Represents a system process with attributes:
- Process ID (PID) — unique identifier assigned by the OS
- Burst Time — how long the process needs the CPU
- Memory Requirement — how much RAM the process uses
- Priority — scheduling priority (lower nice value = higher priority)
- Status — running, stopped, sleeping, zombie

In our implementation, we use psutil.Process objects which provide all
these attributes directly from the operating system.

### 4.2 Resource Manager (monitor.py)

Handles real-time system monitoring:
- Uses psutil to read CPU and Memory percentages
- Stores historical data in a circular buffer (deque with maxlen=50)
- Performs a "warm-up" call to psutil.cpu_percent() on startup
  (first call always returns 0.0 because psutil needs a baseline)
- Falls back to blocking measurement (interval=0.5s) if non-blocking
  returns 0.0

Key function:
  get_data() → returns (cpu%, mem%, cpu_history[], mem_history[])

### 4.3 Adaptive Logic (adaptive_logic.py)

Implements two core OS scheduling concepts:

A) Adaptive Reallocation:
   - If CPU usage > 80% threshold → redistribute CPU among processes
     based on their priority values (high priority gets more CPU)
   - If Memory usage > threshold → find the process with the LOWEST
     priority and suspend it to free up memory
   - This mimics the OS kernel's OOM (Out-Of-Memory) killer

B) Priority Aging:
   - Problem: Low-priority processes may NEVER get CPU time (starvation)
   - Solution: Every cycle, increment priority of "ready" processes by 1
   - Over time, even the lowest-priority process gains enough priority
     to execute
   - This is used in Multilevel Feedback Queue (MLFQ) scheduling

### 4.4 Prediction Engine (predictor.py)

Uses Machine Learning to predict future CPU usage:

Algorithm: Linear Regression (Supervised Learning)
- Training data: X = time indices [0,1,2,...,n], Y = CPU values
- Model finds best-fit line: y = mx + b (minimizes squared error)
- Predicts next 10 time steps by extrapolating the line
- Requires minimum 5 data points to avoid noisy predictions

Library: scikit-learn (sklearn.linear_model.LinearRegression)

### 4.5 Anomaly Detection (in main.py)

Algorithm: Z-Score Statistical Method
- Calculates mean (μ) and standard deviation (σ) of CPU history
- If current CPU > μ + 2σ → flagged as anomaly
- Based on empirical rule: ~95% of data falls within 2σ of mean
- Anything beyond 2σ is statistically unusual
- Only activates after collecting 10+ data points

### 4.6 Auto Priority Adjustment (utils.py)

Iterates through all system processes:
- If a process uses > 20% CPU → boost its priority (nice = -5)
- Otherwise → reduce its priority (nice = 5)
- This is the adaptive allocation in action — the system automatically
  gives more resources to processes that need them

### 4.7 Authentication System (in main.py + users.json)

- Credentials stored in users.json: {"admin": "1234", ...}
- Hardcoded defaults as fallback if file is missing
- Uses Streamlit session_state to track login status
- session_state persists data across page reruns
- st.stop() prevents dashboard rendering for unauthenticated users

### 4.8 Main Controller (main.py — web app)

The central file (534 lines) that integrates all modules:

  1. Loads CSS styles (glassmorphism dark theme)
  2. Handles authentication (login/logout)
  3. Collects real-time data via psutil
  4. Stores history in session_state (last 60 readings)
  5. Runs anomaly detection (Z-score)
  6. Runs CPU prediction (trend extrapolation)
  7. Computes health score: Health = 100 - (0.5×CPU + 0.5×Memory)
  8. Renders metric cards, alerts, charts, gauge
  9. Generates context-aware recommendations
  10. Provides process management (kill/stop/start/boost)

Auto-refresh: st_autorefresh(interval=3000) reruns the script every
3 seconds, keeping all data live.

---

## 5. Data Flow

```
Step 1: PROCESS CREATION
        System processes are already running on the OS.
        psutil reads their information.

Step 2: STATIC ALLOCATION
        Each process has its default priority (nice=0) and
        resource allocation assigned by the OS.

Step 3: MONITOR UTILIZATION
        monitor.py / main.py reads CPU% and Memory% every 3 seconds.
        Data is appended to circular buffers.

Step 4: THRESHOLD CHECK
        CPU checked against threshold (default 80%).
        Memory checked against configured limit.
        Anomaly detection runs (Z-score check).

Step 5: ADAPTIVE REALLOCATION
        If CPU > 80%: redistribute CPU based on priority.
        If Memory > limit: suspend lowest priority process.
        Auto-adjust priorities: high-CPU processes get boosted.

Step 6: PRIORITY AGING
        All "ready" (waiting) processes get priority += 1.
        Prevents starvation of low-priority processes.

Step 7: PERFORMANCE COMPARISON
        Health score calculated: 100 - (0.5×CPU + 0.5×Memory).
        Predictions generated for next 10 time steps.
        Recommendations generated based on current state.

Step 8: LOGGING & DISPLAY
        All metrics displayed on dashboard.
        Charts updated with new data points.
        Alerts shown based on severity.
        Process table refreshed.
```

---

## 6. Key Algorithms Explained

### 6.1 Health Score Calculation

  Formula: Health = 100 - (0.5 × CPU% + 0.5 × Memory%)

  Examples:
  | CPU  | Memory | Health | Status    |
  |------|--------|--------|-----------|
  | 10%  | 30%    | 80.0%  | Excellent |
  | 50%  | 60%    | 45.0%  | Moderate  |
  | 90%  | 85%    | 12.5%  | Critical  |

  Both CPU and Memory have equal weight (50-50).
  Higher score = healthier system.

### 6.2 Z-Score Anomaly Detection

  1. Collect CPU history: [c1, c2, c3, ..., cn]
  2. Calculate mean: μ = sum(history) / n
  3. Calculate std deviation: σ = sqrt(sum((ci - μ)²) / n)
  4. Check: if current_cpu > μ + 2σ → ANOMALY

  Based on normal distribution:
  - 68% of data within 1σ
  - 95% of data within 2σ  ← our threshold
  - 99.7% of data within 3σ

### 6.3 Linear Regression Prediction

  1. Training: X = [0, 1, 2, ..., n] (time steps)
              Y = [cpu_0, cpu_1, ..., cpu_n] (CPU values)
  2. Model: Finds slope (m) and intercept (b) for y = mx + b
  3. Minimizes: Sum of Squared Errors = Σ(yi - (mxi + b))²
  4. Prediction: Extend line to x = [n+1, n+2, ..., n+10]
  5. Clamped to [0, 100] range

### 6.4 Priority Aging

  Each cycle:
    for every process in "ready" state:
        process.priority += 1

  Example progression:
  | Cycle | Process A (init=1) | Process B (init=5) | Process C (init=10) |
  |-------|--------------------|--------------------|---------------------|
  | 0     | 1                  | 5                  | 10                  |
  | 1     | 2                  | 6                  | 10 (running)        |
  | 2     | 3                  | 7                  | 10                  |
  | 5     | 6                  | 10                 | 10                  |
  | 10    | 11 ← now highest!  | 15                 | 10                  |

  Process A (initially lowest) eventually gets the highest priority.

---

## 7. OS Concepts Implemented

### 7.1 Process Scheduling
- Priority-based scheduling: higher priority → more CPU time
- Nice values (Unix): -20 (highest) to +19 (lowest), default 0
- proc.nice(-10) gives a process higher priority

### 7.2 Resource Allocation
- Static: initial default allocation by OS
- Dynamic/Adaptive: reallocate based on real-time usage
- Similar to Completely Fair Scheduler (CFS) in Linux

### 7.3 Starvation & Prevention
- Starvation: low-priority process never gets CPU
- Prevention: priority aging (increment priority over time)
- Used in Multilevel Feedback Queue (MLFQ)

### 7.4 Process States
- Running: actively using CPU
- Ready: waiting for CPU (in ready queue)
- Stopped/Suspended: paused via SIGSTOP signal
- Terminated: killed via SIGTERM signal
- Zombie: process finished but entry still in process table

### 7.5 Memory Management
- Monitor memory utilization percentage
- When memory is critically full → suspend lowest priority process
- Similar to OOM (Out-Of-Memory) killer in Linux kernel

### 7.6 Signals (Process Control)
- SIGTERM → proc.terminate() → graceful shutdown request
- SIGSTOP → proc.suspend() → pause process (can resume)
- SIGCONT → proc.resume() → continue paused process
- SIGKILL → proc.kill() → force kill (cannot be caught)

---

## 8. Technologies Used

| Technology       | Purpose                                      |
|------------------|----------------------------------------------|
| Python           | Core programming language                    |
| psutil           | Cross-platform system monitoring library     |
| Streamlit        | Web dashboard framework (Python-only)        |
| Plotly           | Interactive, zoomable charts                 |
| NumPy            | Numerical operations (mean, std deviation)   |
| Pandas           | DataFrame for process table display          |
| scikit-learn     | Machine Learning (Linear Regression model)   |
| Tkinter          | Desktop GUI framework (built into Python)    |
| Matplotlib       | Static graphs for desktop app                |
| streamlit-       | Auto-refreshes Streamlit page every 3 sec    |
|   autorefresh    |                                              |

---

## 9. Security Considerations

- Authentication required before accessing dashboard
- Credentials stored in JSON file (could be improved with hashing)
- Process operations (kill/stop/boost) may require admin privileges
- Some system processes are protected by the OS and cannot be modified

---

## 10. Future Enhancements

- Docker containerization for easy deployment
- Cloud-based monitoring (AWS CloudWatch integration)
- AI-based anomaly detection (neural networks instead of Z-score)
- Multi-user role-based access control
- Kubernetes integration for container orchestration
- Password hashing (bcrypt) for improved security
- Historical data persistence (database instead of in-memory)
- Email/SMS alerts for critical system states