# crash_simulator — Projet Simulateur de Crashs v3.0

## Description

Ce projet est le **simulateur indépendant** de crashs. Il génère des crashs aléatoires, produit un fichier CSV de rapport et des fichiers `.core` via le noyau Linux. Sa sortie est consommée par le projet `crash_analyzer`.

## Structure

```
crash_simulator/
├── CMakeLists.txt
├── scenario.cfg                    ← configuration du simulateur
├── simulator/
│   ├── include/
│   │   ├── CrashTypes.hpp
│   │   ├── Simulator.hpp
│   │   └── Randomizer.hpp
│   └── src/
│       ├── simulator_main.cpp      ← point d'entrée
│       ├── Simulator.cpp
│       └── Randomizer.cpp
├── coredump_handler/
│   ├── inc/
│   │   ├── CoreDump.hpp
│   │   ├── CoreDumpConfig.hpp
│   │   ├── SystemMetrics.hpp
│   │   ├── Platform.hpp
│   │   ├── Options.hpp
│   │   └── BacktraceCollector.hpp
│   └── src/
│       ├── main.cpp
│       ├── CoreDump.cpp
│       ├── CoreDumpConfig.cpp
│       ├── SystemMetrics.cpp
│       └── BacktraceCollector.cpp
├── scripts/
│   ├── run_pipeline.sh             ← pipeline complet (sim + ana)
│   └── setup_coredump.sh           ← configuration kernel coredumps
└── simulator_output/               ← créé à l'exécution
    ├── crash_report.csv
    └── coredumps/
        └── core.<exe>.<pid>.<ts>
```

## Prérequis

```bash
sudo apt-get install -y cmake ninja-build g++ gdb
```

## Compilation

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug
cmake --build . --parallel $(nproc)
cd ..
```

Les binaires sont générés dans `build/bin/` :
- `crash_simulator`
- `coredump_handler`

## Configuration des coredumps OS (une seule fois, root requis)

```bash
ulimit -c unlimited
sudo bash scripts/setup_coredump.sh simulator_output/coredumps
# Vérifie :
cat /proc/sys/kernel/core_pattern
```

## Exécution

### Lancer le simulateur seul

```bash
./build/bin/crash_simulator --config scenario.cfg
```

Le simulateur génère :
- `simulator_output/crash_report.csv` — rapport CSV des crashs
- `simulator_output/coredumps/core.<exe>.<pid>.<ts>` — fichiers `.core` noyau

### Vérifier le handler coredump

```bash
./build/bin/coredump_handler --status
```

### Pipeline complet (simulateur + analyseur en un script)

```bash
bash scripts/run_pipeline.sh
# Options :
bash scripts/run_pipeline.sh --no-dashboard   # sans Streamlit
bash scripts/run_pipeline.sh --clean          # recompile from scratch
```

> **Note** : `run_pipeline.sh` appelle également `crash_analyzer`.
> Si le projet `crash_analyzer` est séparé, assurez-vous que son binaire
> est dans `PATH` ou adaptez le chemin dans le script.

## Configuration — `scenario.cfg`

```ini
crash_count=10        # nombre de crashs à générer
intensity=7           # intensité 1-10
logging=true
output_dir=simulator_output
output_csv=crash_report.csv
delay_ms=300          # délai entre crashs (ms)
```

## Sortie produite (input du projet analyzer)

| Fichier | Description |
|---------|-------------|
| `simulator_output/crash_report.csv` | CSV à passer à `crash_analyzer --input` |
| `simulator_output/coredumps/core.*` | Fichiers `.core` à passer à `crash_analyzer --cores` |
