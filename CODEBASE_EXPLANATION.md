# Crash Analysis & Simulation System - Complete Codebase Explanation

## Table of Contents
1. [System Overview](#system-overview)
2. [Architecture](#architecture)
3. [Project 1: Crash Simulator](#project-1-crash-simulator)
4. [Project 2: Crash Analyzer](#project-2-crash-analyzer)
5. [Data Flow](#data-flow)
6. [Components Deep Dive](#components-deep-dive)
7. [Scripts & Orchestration](#scripts--orchestration)
8. [Configuration](#configuration)

---

## System Overview

This is an **intelligent crash analysis and simulation system** designed for embedded Linux environments. It serves as a research and testing platform that:

1. **Generates** realistic software crashes across 18+ crash categories
2. **Captures** crash artifacts (core dumps, system metrics, backtraces)
3. **Analyzes** crashes using pattern matching and machine learning
4. **Proposes** solutions tailored for embedded systems
5. **Visualizes** findings through an interactive web dashboard

### Core Purpose
- **Simulate** realistic failure scenarios for embedded systems
- **Capture** crashes at the OS level using Linux kernel mechanisms
- **Extract** forensic information from core dumps
- **Analyze** patterns to identify root causes
- **Provide** actionable solutions and recommendations

### Technology Stack
- **Languages**: C++17 (core), Python 3 (UI), Bash (orchestration)
- **Databases**: SQLite (lightweight, embedded-friendly)
- **Tools**: GDB (debugging), Streamlit (web framework), Plotly (visualization)
- **Platform**: Linux (kernel integration via `/proc/sys/kernel/core_pattern`)

---

## Architecture

### High-Level System Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    COMPLETE PIPELINE                        │
└─────────────────────────────────────────────────────────────┘

Phase 1: SIMULATION
┌──────────────────────┐
│ scenario.cfg         │
│ (crash_count=10,     │
│  intensity=7)        │
└──────────┬───────────┘
           ↓
┌──────────────────────────────────────────┐
│ crash_simulator_project                  │
│ ├─ Randomizer (selects crash type)      │
│ ├─ Simulator (triggers crash)           │
│ └─ CrashTypes (18 crash categories)     │
└──────────┬───────────────────────────────┘
           ↓
    ┌──────────────┬──────────────┐
    ↓              ↓
crash_report.csv  core.* files
(metadata)        (kernel dumps)

Phase 2: ORCHESTRATION
┌──────────────────────┐
│ input_analyzer       │
│ or                   │
│ run_pipeline.sh      │
└──────────┬───────────┘
           ↓

Phase 3: ANALYSIS
┌────────────────────────────────────┐
│ crash_analyzer_project             │
│ ├─ CoreFileParser (GDB)           │
│ ├─ PatternMatcher (patterns)      │
│ ├─ MLAnalyzer (statistics)        │
│ ├─ SolutionProposer (fixes)       │
│ └─ DatabaseManager (SQLite)       │
└────────────┬──────────────────────┘
             ↓
    ┌────────────────────┬─────────────┐
    ↓                    ↓
analysis_report.csv  crash_analysis.db
(enriched data)      (results)

Phase 4: VISUALIZATION
┌──────────────────────┐
│ dashboard.py         │
│ (Streamlit UI)       │
│ ├─ Overview          │
│ ├─ Timeline          │
│ ├─ Severity Heatmap  │
│ ├─ AI Insights       │
│ └─ Core Files Viewer │
└──────────────────────┘
```

### Two Main Projects Structure

```
test_separated/
├── crash_simulator_project/          ← Generates crashes
│   ├── simulator/                    ← Crash generation logic
│   │   ├── include/
│   │   │   ├── CrashTypes.hpp       ← 18 crash categories
│   │   │   ├── Simulator.hpp        ← Main orchestrator
│   │   │   └── Randomizer.hpp       ← Random crash selection
│   │   └── src/
│   │       ├── simulator_main.cpp   ← Entry point
│   │       ├── Simulator.cpp        ← Implementation
│   │       └── Randomizer.cpp       ← Implementation
│   ├── scripts/
│   │   ├── run_pipeline.sh          ← End-to-end orchestration
│   │   └── setup_coredump.sh        ← OS configuration
│   └── scenario.cfg                 ← Configuration
│
└── crash_analyzer_project/          ← Analyzes crashes
    ├── analyzer/                    ← Main analysis engine
    │   ├── include/
    │   │   ├── CoreAnalyzer.hpp
    │   │   ├── CoreFileParser.hpp   ← GDB wrapper
    │   │   ├── PatternMatcher.hpp   ← Pattern recognition
    │   │   ├── MLAnalyzer.hpp       ← Machine learning
    │   │   ├── SolutionProposer.hpp ← Generate fixes
    │   │   ├── DatabaseManager.hpp  ← SQLite interface
    │   │   └── CSVExporter.hpp      ← Output formatting
    │   └── src/
    │       ├── main.cpp            ← Entry point
    │       └── [implementations]
    ├── coredump_handler/            ← Kernel integration
    │   ├── inc/
    │   │   ├── CoreDump.hpp        ← Core file structure
    │   │   ├── SystemMetrics.hpp   ← Metrics collection
    │   │   └── BacktraceCollector.hpp
    │   └── src/
    │       ├── main.cpp           ← Entry point
    │       └── [implementations]
    ├── dashboard/
    │   └── dashboard.py           ← Streamlit web UI
    ├── input_analyzer             ← Shell script bridge
    └── test/
        └── test_suite.cpp          ← Automated tests
```

---

## Project 1: Crash Simulator

### Purpose
Autonomously generate realistic software crashes for testing and analysis. Requires zero manual intervention.

### Components

#### 1. **Simulator** (`Simulator.hpp` / `Simulator.cpp`)
Main orchestrator class that manages the crash generation process.

**Key Responsibilities:**
- Load configuration from `scenario.cfg`
- Iterate crash_count times
- For each iteration:
  - Ask Randomizer to select a crash type
  - Trigger the crash
  - Record crash metadata
- Write results to CSV and trigger core dump

**Key Methods:**
- `run()` - Main execution loop
- `triggerCrash(CrashType type)` - Execute specific crash
- `recordCrash(...)` - Write crash metadata to CSV
- `getRandomizer()` - Get randomizer instance

**Data Structure:**
```cpp
struct Crash {
  timestamp_t timestamp;
  CrashType category;
  uint32_t seed;
  int recursion_depth;
  std::string description;
  int signal_number;
};
```

#### 2. **Randomizer** (`Randomizer.hpp` / `Randomizer.cpp`)
Pseudo-random crash selector with configurable intensity.

**Key Responsibilities:**
- Maintain internal RNG state with seed
- Select random crash type from 18 categories
- Apply intensity weighting (1-10 scale)
- Generate recursion depth based on intensity

**Key Methods:**
- `getRandomCrashCategory()` - Returns random CrashType
- `setIntensity(int level)` - Set crash intensity
- `setSeed(uint32_t seed)` - Control randomness

**Intensity Effect:**
- Level 1-3: Shallow crashes (low recursion depth)
- Level 4-7: Medium crashes (moderate recursion)
- Level 8-10: Deep crashes (high recursion, high memory pressure)

#### 3. **CrashTypes** (`CrashTypes.hpp`)
Defines all 18 supported crash categories.

**Memory Crashes:**
- `SEGMENTATION_FAULT` - Access invalid memory
- `HEAP_CORRUPTION` - Corrupt heap metadata
- `STACK_OVERFLOW` - Exhaust stack space
- `USE_AFTER_FREE` - Access freed memory
- `DOUBLE_FREE` - Free same memory twice
- `STACK_BUFFER_OVERFLOW` - Overflow stack buffer

**Arithmetic Crashes:**
- `DIVISION_BY_ZERO` - Divide by zero
- `RANDOM_MATH_FAULT` - Random arithmetic error

**System Crashes:**
- `DEADLOCK` - Create mutex deadlock
- `ILLEGAL_INSTRUCTION` - Execute invalid instruction
- `ASSERTION_FAILURE` - Trigger assertion
- `ABORT` - Call abort()
- `KILL_SIGNAL` - Send SIGKILL

**Advanced Crashes:**
- `BUS_ERROR` - Misaligned memory access
- `SYSTEM_CALL_FAILURE` - Failing system call
- `ACCESS_VIOLATION` - Privilege violation
- `TIMEOUT` - Long-running operation
- `INVALID_HANDLE` - Invalid resource handle

### Configuration File (`scenario.cfg`)

```ini
crash_count=10          # Number of crashes to generate per run
intensity=7             # Crash intensity level (1-10)
logging=true            # Enable console logging
output_dir=simulator_output     # Output directory
output_csv=crash_report.csv     # CSV filename
delay_ms=300            # Delay between crashes (milliseconds)
```

### Output Format

**CSV File: `crash_report.csv`**
```
timestamp,crash_category,seed,recursion_depth,description,signal_number
1234567890,SEGMENTATION_FAULT,42,3,Access to 0x0,11
1234567891,HEAP_CORRUPTION,43,5,Corrupt heap,6
1234567892,STACK_OVERFLOW,44,10,Stack exhausted,11
...
```

**Core Files: `core.crash_simulator.{PID}.{TIMESTAMP}`**
- Binary format generated by Linux kernel
- Contains process memory, registers, thread info
- Used by GDB for forensic analysis

---

## Project 2: Crash Analyzer

### Purpose
Intelligently analyze crash artifacts using GDB, pattern matching, and machine learning to extract insights and propose solutions.

### Three Main Executables

#### 1. **crash_analyzer** - Main Analysis Engine

**Entry Point:** `analyzer/src/main.cpp`

**Command Signature:**
```bash
crash_analyzer --cores <core_dir> \
               --input <csv_file> \
               --output <output_dir> \
               --db <database_path> \
               --binary <binary_path>
```

**Parameters:**
- `--cores` - Directory containing core dump files
- `--input` - Path to crash_report.csv from simulator
- `--output` - Where to write analysis results
- `--db` - SQLite database path for storing results
- `--binary` - Path to the crashed binary (for GDB symbol lookup)

### Core Components

#### 1. **CoreAnalyzer** (`CoreAnalyzer.hpp` / `CoreAnalyzer.cpp`)
Master orchestrator that coordinates all analysis steps.

**Responsibilities:**
1. Load crash CSV data
2. For each crash record:
   - Parse core file (extract backtrace, registers, signal)
   - Apply pattern matching
   - Run ML analysis
   - Generate solutions
   - Store results in database
3. Export enriched CSV and JSON

**Key Methods:**
- `analyzeCrashes(...)` - Main analysis pipeline
- `processCoreDump(corepath)` - Single crash analysis
- `exportResults(...)` - Write outputs

#### 2. **CoreFileParser** (`CoreFileParser.hpp` / `CoreFileParser.cpp`)
GDB wrapper that extracts forensic information from core dumps.

**Responsibilities:**
- Execute GDB non-interactively on core files
- Extract backtrace (full call stack)
- Extract registers (CPU state at crash)
- Extract signal info (SIGSEGV, SIGABRT, etc.)
- Extract thread list and thread backtraces
- Parse memory mappings

**GDB Integration:**
```bash
gdb --batch --quiet \
    --ex "file <binary>" \
    --ex "core <core_file>" \
    --ex "bt full" \
    --ex "info threads" \
    --ex "registers" \
    <binary>
```

**Output Structure:**
```cpp
struct CoreFileInfo {
  std::string core_path;
  std::string binary_path;
  std::string crash_signal;        // e.g., "SIGSEGV"
  int signal_number;               // 11
  unsigned long fault_address;     // Memory address
  std::string timestamp;
  
  std::vector<ThreadInfo> threads;
  struct ThreadInfo {
    int thread_id;
    std::vector<StackFrame> frames;  // Call stack
    struct StackFrame {
      std::string function_name;
      std::string file_name;
      int line_number;
      std::string address;
    };
    std::map<std::string, std::string> registers;
  };
  
  std::string top_function;        // Most recent function
  std::string top_file;
  int top_line;
  std::string raw_backtrace;       // Full GDB output
};
```

#### 3. **PatternMatcher** (`PatternMatcher.hpp` / `PatternMatcher.cpp`)
Pattern recognition engine for crash analysis.

**6 Built-in Embedded Patterns:**

1. **Memory Risk Pattern**
   - Detects: SIGSEGV, SEGMENTATION_FAULT
   - Keywords: "null pointer", "access denied", "invalid address"
   - Risk Level: CRITICAL
   - Solution: Add null checks, bounds validation

2. **Stack Pressure Pattern**
   - Detects: STACK_OVERFLOW, STACK_BUFFER_OVERFLOW
   - Keywords: "stack", "buffer", "overflow"
   - Risk Level: HIGH (critical for embedded)
   - Solution: Reduce stack usage, use static allocation

3. **Resource Leak Pattern**
   - Detects: Repeated allocations in backtrace
   - Keywords: "malloc", "allocate", "new"
   - Risk Level: MEDIUM
   - Solution: Add cleanup code, use RAII

4. **Synchronization Pattern**
   - Detects: DEADLOCK, multi-threaded crashes
   - Keywords: "lock", "mutex", "thread"
   - Risk Level: CRITICAL
   - Solution: Review locking order, use timeouts

5. **Arithmetic Fault Pattern**
   - Detects: DIVISION_BY_ZERO, FLOATING_POINT_ERROR
   - Keywords: "division", "math", "zero"
   - Risk Level: MEDIUM
   - Solution: Add input validation

6. **System Constraint Pattern**
   - Detects: OOM, CPU throttling, resource exhaustion
   - Keywords: "memory", "resource", "limit"
   - Risk Level: HIGH
   - Solution: Profile memory, optimize algorithms

**Confidence Scoring:**
- 1.0 = Exact match (e.g., function name contains "divide_by_zero")
- 0.7-0.99 = Strong match (e.g., backtrace contains "malloc")
- 0.4-0.7 = Weak match (e.g., signal alone)
- 0.0-0.4 = No match

**Key Methods:**
- `analyze(CoreFileInfo&)` - Analyze crash
- `scorePattern(...)` - Calculate confidence (0-1.0)
- `getRecommendation()` - Get pattern-based solution

#### 4. **MLAnalyzer** (`MLAnalyzer.hpp` / `MLAnalyzer.cpp`)
Statistical machine learning for crash analysis.

**ML Techniques:**

1. **Frequency Analysis**
   - Count crash type occurrences
   - Calculate percentages
   - Identify most common crash types

2. **Keyword Extraction**
   - Parse backtrace for function names
   - Extract symbols from core dump
   - Build frequency map

3. **Similarity Detection**
   - Compare new crash against historical crashes
   - Calculate similarity score (0-1.0)
   - Suggest previous solutions

4. **Predictive Analysis**
   - Estimate likelihood of similar crashes
   - Predict crash time window
   - Estimate impact severity

**Key Methods:**
- `analyzeFrequency(...)` - Crash type frequency
- `extractKeywords(...)` - Get important symbols
- `findSimilarCrashes(...)` - Find historical matches
- `getPrediction()` - Predicted crash pattern

#### 5. **SolutionProposer** (`SolutionProposer.hpp` / `SolutionProposer.cpp`)
Generate actionable fixes and recommendations.

**Solution Categories:**

1. **Immediate Actions** (Do now)
   - Add assertion checks
   - Validate input parameters
   - Add null checks
   - Example: `if (ptr == NULL) return ERROR;`

2. **Preventive Measures** (Design fix)
   - Redesign architecture
   - Remove unsafe patterns
   - Refactor data structures
   - Example: Use fixed-size arrays instead of dynamic allocation

3. **Embedded-Specific Solutions** (Resource-aware)
   - Optimize for limited RAM
   - Optimize for limited stack
   - Reduce context switches
   - Use static allocation
   - Example: Pre-allocate objects at startup

4. **Monitoring & Testing**
   - Add debug logging
   - Add watchdogs
   - Add unit tests
   - Example: Periodic memory profiling

**Severity Levels:**
- CRITICAL - Fix immediately (memory/deadlock)
- HIGH - Fix soon (resource leaks)
- MEDIUM - Fix when time permits (edge cases)
- LOW - Future optimization

**Estimated Fix Time:**
- CRITICAL: 1-4 hours
- HIGH: 4-8 hours
- MEDIUM: 8-16 hours
- LOW: 16+ hours

**Key Methods:**
- `generateSolution(CoreFileInfo&, AnalysisResult&)` - Create fix
- `getSeverity()` - Return severity level
- `getEstimatedFixTime()` - Estimated hours

#### 6. **DatabaseManager** (`DatabaseManager.hpp` / `DatabaseManager.cpp`)
SQLite interface for persistent storage.

**Database Schema:**

```sql
CREATE TABLE crashes (
  id INTEGER PRIMARY KEY,
  timestamp TEXT,
  crash_type TEXT,
  signal_number INTEGER,
  fault_address TEXT,
  backtrace TEXT,
  ml_confidence REAL,        -- 0.0 to 1.0
  pattern_match TEXT,
  solution_text TEXT,
  severity_level TEXT,       -- CRITICAL/HIGH/MEDIUM/LOW
  estimated_fix_time INT,    -- hours
  created_at TEXT
);

CREATE TABLE crash_history (
  crash_id INTEGER,
  pattern TEXT,
  keyword TEXT,
  count INTEGER,
  FOREIGN KEY(crash_id) REFERENCES crashes(id)
);
```

**Key Methods:**
- `connect(path)` - Connect to database
- `insertCrashRecord(...)` - Store crash analysis
- `querySimilarCrashes(...)` - Find similar crashes
- `exportToCSV(...)` - Export all records

#### 7. **CSVExporter** (`CSVExporter.hpp` / `CSVExporter.cpp`)
Export analysis results in structured formats.

**Output Files:**

1. **analysis_report.csv** - Enriched analysis
```
timestamp,crash_type,confidence,severity,solution,estimated_hours
1234567890,SEGMENTATION_FAULT,0.95,CRITICAL,"Add null checks",2
1234567891,HEAP_CORRUPTION,0.87,HIGH,"Review allocator",4
```

2. **analysis_report.csv.json** - Structured format
```json
{
  "crashes": [
    {
      "timestamp": 1234567890,
      "type": "SEGMENTATION_FAULT",
      "confidence": 0.95,
      "severity": "CRITICAL",
      "solution": "Add null checks",
      "ml_analysis": {...},
      "pattern_match": {...}
    }
  ]
}
```

**Key Methods:**
- `exportToCSV(...)` - Write CSV
- `exportToJSON(...)` - Write JSON
- `formatRecord(...)` - Format single record

### Analysis Pipeline (Step-by-Step)

```
FOR EACH crash record in crash_report.csv:

1. CORE FILE PARSING
   ├─ Read CSV row (timestamp, category, signal)
   ├─ Locate core file: core.simulator.{PID}.{timestamp}
   ├─ Execute GDB to extract:
   │  ├─ Backtrace (full call stack)
   │  ├─ Registers (CPU state)
   │  ├─ Threads (multi-threaded info)
   │  └─ Signal details (fault address)
   └─ Return CoreFileInfo structure

2. PATTERN MATCHING
   ├─ Match crash signal to patterns
   ├─ Scan backtrace for keywords
   ├─ Calculate confidence (0.0-1.0)
   ├─ Identify pattern category
   └─ Return PatternMatch result

3. ML ANALYSIS
   ├─ Frequency analysis (type distribution)
   ├─ Keyword extraction (from backtrace)
   ├─ Similarity search (compare to history)
   ├─ Calculate ML confidence score
   └─ Return MLAnalysisResult

4. SOLUTION GENERATION
   ├─ Determine severity (CRITICAL/HIGH/MEDIUM/LOW)
   ├─ Generate immediate actions
   ├─ Generate preventive measures
   ├─ Generate embedded-specific solutions
   ├─ Estimate fix time
   └─ Return SolutionProposal

5. DATABASE STORAGE
   ├─ Create crash record with:
   │  ├─ Backtrace
   │  ├─ ML confidence
   │  ├─ Pattern match
   │  ├─ Solution text
   │  └─ Severity level
   └─ Store in SQLite

6. EXPORT RESULTS
   ├─ Write enriched CSV
   ├─ Write JSON sidecar
   └─ Generate report
```

#### 2. **coredump_handler** - OS Integration

**Entry Point:** `coredump_handler/src/main.cpp`

**Purpose:**
Registered as the Linux kernel's core dump receiver. When any process crashes, the kernel pipes core data to this handler.

**Registration:**
```bash
echo "|/path/to/coredump_handler %P %u %g %s %t %h %e" \
    > /proc/sys/kernel/core_pattern
```

**Parameters Passed by Kernel:**
- `%P` - PID
- `%u` - UID
- `%g` - GID
- `%s` - Signal number
- `%t` - Timestamp
- `%h` - Hostname
- `%e` - Executable name

**Key Responsibilities:**
1. Read raw core data from stdin (kernel pipe)
2. Validate core dump (check magic number)
3. Save to `coredumps/core.{exe}.{pid}.{timestamp}`
4. Collect system metrics at crash time
5. Write JSON metadata sidecar
6. Optionally trigger analyzer immediately

**Key Components:**

- **CoreDump** - Core dump data structure
  - Read from stdin
  - Validate magic key (0xDEADBEEF)
  - Save to disk
  - Calculate size/hash

- **SystemMetrics** - System snapshot at crash
  - CPU usage
  - Memory usage
  - I/O statistics
  - Load average
  - Thread count

- **BacktraceCollector** - Cross-platform backtrace
  - Linux: Use `unwind` library or GDB
  - Windows: Use Windows API
  - Collect stack frames
  - Resolve symbols

**Output:**
```
coredumps/
├── core.crash_simulator.474179.1776875190
├── core.crash_simulator.474179.1776875190.json
├── core.crash_simulator.474589.1776875276
└── core.crash_simulator.474589.1776875276.json
```

**JSON Metadata Example:**
```json
{
  "pid": 474179,
  "signal": 11,
  "timestamp": 1776875190,
  "executable": "crash_simulator",
  "system_metrics": {
    "cpu_percent": 45.2,
    "memory_mb": 128,
    "io_read_mb": 512,
    "io_write_mb": 256,
    "load_average": 2.1
  },
  "threads": 4,
  "core_size_bytes": 524288
}
```

#### 3. **test_suite** - Automated Testing

**Entry Point:** `test/test_suite.cpp`

**Purpose:**
Validate analyzer logic and crash detection accuracy.

**Test Categories:**

1. **Pre-Crash Validation**
   - Check crash generator initializes
   - Verify crash types defined
   - Validate randomizer seeding

2. **Crash Detection**
   - Verify core files generated
   - Check CSV format
   - Validate signal numbers

3. **Post-Analysis Validation**
   - Verify GDB integration
   - Check pattern matching
   - Validate ML scoring
   - Test solution generation

4. **Database Tests**
   - Verify schema creation
   - Test record insertion
   - Validate queries
   - Test data integrity

---

## Scripts & Orchestration

### 1. **input_analyzer** - Shell Script Bridge

**Location:** `crash_analyzer_project/input_analyzer`

**Purpose:** Connect simulator output to analyzer with intelligent defaults

**Usage:**
```bash
./input_analyzer <cores_dir> [csv_file] [output_dir] [db_path] [binary]
```

**Parameters:**
- `cores_dir` - Directory with core dump files (required)
- `csv_file` - Path to crash_report.csv (optional)
- `output_dir` - Output directory (optional)
- `db_path` - SQLite database path (optional)
- `binary` - Path to crashed binary (optional)

**Logic:**
1. Validate cores directory exists
2. Locate `crash_analyzer` binary:
   - Search `build/bin/crash_analyzer`
   - Search in PATH
   - Use absolute path if provided
3. Count core files in directory
4. Build command with parameters
5. Execute analyzer
6. Check exit code
7. Report success/failure
8. Display output files

### 2. **run_pipeline.sh** - Full End-to-End Orchestration

**Location:** `crash_simulator_project/scripts/run_pipeline.sh`

**Purpose:** Complete workflow from build to dashboard

**Complete Workflow:**

```bash
# Step 0: OS Configuration
ulimit -c unlimited          # Enable unlimited core dumps
mkdir -p simulator_output
mkdir -p coredumps

# Step 1: Build All Projects
cmake -B build
make -C build -j$(nproc)     # Parallel build
# Generates: crash_simulator, crash_analyzer, coredump_handler, test_suite

# Step 2: Setup Core Dump Handler
./scripts/setup_coredump.sh  # Register handler with kernel

# Step 3: Run Simulator
./build/bin/crash_simulator --config scenario.cfg
# Outputs: crash_report.csv + core.* files

# Step 4: Run Analyzer
./input_analyzer ./simulator_output/coredumps crash_report.csv
# Outputs: analysis_report.csv + crash_analysis.db

# Step 5: Run Tests
./build/bin/test_suite       # Validate pipeline

# Step 6: Launch Dashboard (Optional)
streamlit run dashboard/dashboard.py
# Opens web UI at localhost:8501
```

### 3. **setup_coredump.sh** - Kernel Configuration

**Purpose:** Register coredump_handler as system-wide core dump receiver

**Actions:**
```bash
# Enable unlimited core dumps
ulimit -c unlimited

# Register handler (requires root/sudo)
echo "|/full/path/to/coredump_handler %P %u %g %s %t %h %e" \
    | sudo tee /proc/sys/kernel/core_pattern

# Verify setup
cat /proc/sys/kernel/core_pattern
```

---

## Configuration

### scenario.cfg - Simulator Configuration

```ini
# crash_simulator configuration file

# Number of crashes to generate in a single run
crash_count=10

# Crash intensity level (1=low, 10=high)
# Affects recursion depth and memory pressure
intensity=7

# Enable console logging
logging=true

# Output directory for crash artifacts
output_dir=simulator_output

# CSV filename for crash metadata
output_csv=crash_report.csv

# Delay between crashes (milliseconds)
delay_ms=300

# Random seed (optional, for reproducibility)
# seed=12345
```

### Build Configuration (CMakeLists.txt)

**Simulator Project:**
```cmake
cmake_minimum_required(VERSION 3.14)
project(CrashSimulator)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -O2")

add_executable(crash_simulator simulator/src/simulator_main.cpp ...)
target_link_libraries(crash_simulator pthread)
```

**Analyzer Project:**
```cmake
cmake_minimum_required(VERSION 3.14)
project(CrashAnalyzer)

set(CMAKE_CXX_STANDARD 17)

# Link required libraries
find_package(Threads REQUIRED)
find_package(SQLite3 REQUIRED)

add_executable(crash_analyzer analyzer/src/main.cpp ...)
target_link_libraries(crash_analyzer
    Threads::Threads
    SQLite::SQLite3
    dl              # For GDB integration
)

add_executable(coredump_handler coredump_handler/src/main.cpp ...)
add_executable(test_suite test/test_suite.cpp ...)
```

---

## Data Flow Examples

### Example 1: Memory Corruption Detection

```
1. SIMULATOR
   └─ scenario.cfg: crash_count=10, intensity=7
   └─ Crash #3: Randomizer selects HEAP_CORRUPTION
   └─ Simulator::triggerCrash(HEAP_CORRUPTION)
   └─ Linux kernel generates core dump
   
2. OUTPUT
   └─ crash_report.csv:
      "1234567892,HEAP_CORRUPTION,44,5,Corrupt heap,6"
   └─ core.crash_simulator.474179.1776875190 (binary)

3. ANALYZER PARSES
   └─ CoreFileParser::parse() executes GDB
   └─ GDB output:
      "#0 0x7f1234567890 in malloc_consolidate () ..."
      "#1 0x7f1234567888 in free () ..."
      "#2 0x40001234 in corruptHeap () at simulator.cpp:345"
   
4. PATTERN MATCHING
   └─ Backtrace contains "free", "malloc"
   └─ Signal = SIGABRT (typical for heap corruption)
   └─ PatternMatcher: Matches "Resource Leak Pattern"
   └─ Confidence: 0.92

5. ML ANALYSIS
   └─ Keyword extraction: ["malloc", "free", "heap"]
   └─ Frequency: 3 similar crashes in history
   └─ ML Confidence: 0.88

6. SOLUTION GENERATION
   └─ Severity: HIGH
   └─ Immediate: "Add heap validation checks"
   └─ Preventive: "Use custom memory allocator with guards"
   └─ Embedded: "Pre-allocate fixed-size pools at startup"
   └─ Estimated Fix Time: 6 hours

7. DATABASE STORAGE
   └─ Insert crash record with all above info

8. EXPORT
   └─ analysis_report.csv:
      "1234567892,HEAP_CORRUPTION,0.92,HIGH,'Add heap checks',6"
```

### Example 2: Stack Overflow Detection

```
1. SIMULATOR
   └─ Crash: STACK_OVERFLOW with intensity=9
   └─ Result: Recursive function call exhausts stack

2. CORE DUMP
   └─ Signal: SIGSEGV (11)
   └─ Fault Address: 0x7fffffff0000 (stack boundary)

3. GDB BACKTRACE
   └─ #0-#1000+: recursiveFunction() called 1000+ times
   └─ Stack trace shows same function repeatedly

4. PATTERN MATCHING
   └─ Signal: SIGSEGV with stack address
   └─ Backtrace: Same function in all frames
   └─ PatternMatcher: Matches "Stack Pressure Pattern"
   └─ Confidence: 0.99 (nearly certain)

5. ML ANALYSIS
   └─ Keyword: "recursion", "stack"
   └─ Similar history: 5 previous stack overflows
   └─ Similarity: 0.94

6. SOLUTION (EMBEDDED-FOCUSED)
   └─ Severity: CRITICAL (embedded systems have tiny stacks)
   └─ Immediate: "Add recursion depth counter"
   └─ Preventive: "Convert recursion to iteration"
   └─ Embedded: "Allocate temporary buffers from heap, not stack"
   └─ Estimated Fix Time: 4 hours

7. OUTPUT
   └─ CSV record marked CRITICAL with embedded recommendations
   └─ Dashboard highlights as dangerous for embedded systems
```

---

## Key Concepts

### Embedded Systems Consideration
This system is specifically designed for **embedded Linux** where:
- **Stack is limited** (often 64KB-1MB vs 8MB on desktop)
- **Memory is constrained** (64MB-512MB total)
- **Real-time guarantees matter** (no garbage collection pauses)
- **Reliability is critical** (no second chances in production)

Solutions are tailored accordingly:
- Avoid dynamic allocation (use static pools)
- Minimize stack usage (prefer heap allocation)
- Design for failure recovery (watchdogs, monitoring)
- Profile early (catch resource issues before deployment)

### Crash Analysis Confidence Levels
- **0.9-1.0**: Definitive diagnosis (take action immediately)
- **0.7-0.9**: High confidence (likely diagnosis, verify)
- **0.5-0.7**: Medium confidence (possible diagnosis, investigate)
- **0.0-0.5**: Low confidence (uncertain, needs more data)

### Severity Impact on Pipeline
- **CRITICAL**: Blocks deployment, fix before release
- **HIGH**: Should fix before next release
- **MEDIUM**: Fix when convenient
- **LOW**: Enhancement/optimization

---

## Summary

This codebase implements a **complete crash analysis research platform**:

| Component | Purpose | Technology |
|-----------|---------|-----------|
| crash_simulator | Generate crashes | C++17, Linux signals |
| CoreFileParser | Extract forensics | GDB integration |
| PatternMatcher | Recognize patterns | Pattern library, regex |
| MLAnalyzer | Statistical analysis | Frequency, similarity |
| SolutionProposer | Generate fixes | Knowledge base |
| DatabaseManager | Persistent storage | SQLite3 |
| dashboard.py | Visualization | Streamlit, Plotly |

**The pipeline enables:**
1. Repeatable, systematic crash testing
2. Automated crash artifact collection
3. Intelligent forensic analysis
4. Actionable recommendations
5. Historical tracking and correlation
6. Embedded-system-specific insights

This system can be used for:
- **Reliability engineering**: Identify fragile code
- **Embedded systems testing**: Stress test with realistic scenarios
- **Research**: Study crash patterns and recovery strategies
- **Training**: Learn crash analysis and debugging techniques
