# crash_analyzer — Projet Analyseur de Crashs v3.0

## Description

Ce projet est l'**analyseur intelligent** de crashs. Il consomme la sortie du projet `crash_simulator` (fichiers `.core` et CSV) et produit une analyse enrichie via ML, pattern matching et SQLite.

Le fichier `input_analyzer` est le **point d'entrée recommandé** : il prend directement le répertoire de sortie du simulateur et orchestre l'appel à `crash_analyzer`.

## Structure

```
crash_analyzer/
├── CMakeLists.txt
├── input_analyzer                  ← ★ point d'entrée : .core → analyse
├── analyzer/
│   ├── include/
│   │   ├── CoreAnalyzer.hpp
│   │   ├── CoreFileParser.hpp      ← parsing des fichiers .core via GDB
│   │   ├── CSVExporter.hpp
│   │   ├── DatabaseManager.hpp
│   │   ├── PatternMatcher.hpp
│   │   ├── MLAnalyzer.hpp
│   │   └── SolutionProposer.hpp
│   └── src/
│       ├── main.cpp                ← point d'entrée C++
│       ├── CoreAnalyzer.cpp
│       ├── CoreFileParser.cpp
│       ├── CSVExporter.cpp
│       ├── DatabaseManager.cpp
│       ├── PatternMatcher.cpp
│       ├── MLAnalyzer.cpp
│       └── SolutionProposer.cpp
├── test/
│   └── test_suite.cpp              ← suite de tests automatisés
├── dashboard/
│   └── dashboard.py                ← interface Streamlit + Claude AI
└── analyzer_output/                ← créé à l'exécution
    ├── analysis_report.csv
    └── analysis_report.csv.json
```

## Prérequis

```bash
sudo apt-get install -y cmake ninja-build g++ libsqlite3-dev gdb
pip3 install streamlit pandas plotly requests --break-system-packages
```

## Compilation

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug
cmake --build . --parallel $(nproc)
cd ..
```

Les binaires sont générés dans `build/bin/` :
- `crash_analyzer`
- `test_suite`

## Utilisation — `input_analyzer` (méthode recommandée)

`input_analyzer` est un script shell qui prend la sortie du simulateur (fichiers `.core`) et appelle automatiquement `crash_analyzer` avec les bons arguments.

### Syntaxe

```bash
./input_analyzer <cores_dir> [csv_file] [output_dir] [db_path] [binary]
```

### Exemples

```bash
# Cas minimal : répertoire .core uniquement
./input_analyzer ../crash_simulator/simulator_output/coredumps

# Avec le CSV du simulateur (analyse combinée)
./input_analyzer ../crash_simulator/simulator_output/coredumps \
                 ../crash_simulator/simulator_output/crash_report.csv

# Tous les paramètres
./input_analyzer ../crash_simulator/simulator_output/coredumps \
                 ../crash_simulator/simulator_output/crash_report.csv \
                 ./my_output \
                 ./crash.db \
                 ../crash_simulator/build/bin/crash_simulator
```

### Arguments

| Position | Nom | Obligatoire | Défaut | Description |
|----------|-----|-------------|--------|-------------|
| `$1` | `cores_dir` | ✅ | — | Répertoire des fichiers `.core` (sortie du simulateur) |
| `$2` | `csv_file` | ❌ | *(aucun)* | `crash_report.csv` produit par le simulateur |
| `$3` | `output_dir` | ❌ | `analyzer_output` | Répertoire de sortie de l'analyse |
| `$4` | `db_path` | ❌ | `crash_analysis.db` | Fichier SQLite |
| `$5` | `binary` | ❌ | *(auto-detect)* | Binaire du simulateur (pour GDB) |

## Utilisation directe — `crash_analyzer`

```bash
./build/bin/crash_analyzer \
  --input  ../crash_simulator/simulator_output/crash_report.csv \
  --cores  ../crash_simulator/simulator_output/coredumps \
  --output analyzer_output \
  --db     crash_analysis.db

# Options complètes :
#   --input  FILE   CSV depuis crash_simulator
#   --cores  DIR    Répertoire des fichiers .core
#   --binary FILE   Binaire pour la résolution GDB
#   --output DIR    Répertoire de sortie
#   --db     FILE   Chemin SQLite
#   --no-cores      Ignorer les fichiers .core
```

## Tests automatisés

Le `test_suite` lance le pipeline complet (simulateur + analyseur) en appelant les binaires.

> ⚠️ **Important** : `test_suite` cherche `crash_simulator` dans le même répertoire `build/bin/`.
> Pour l'exécuter, copiez ou liez le binaire `crash_simulator` depuis le projet simulateur :

```bash
# Copier le binaire du simulateur dans le répertoire bin de l'analyseur
cp ../crash_simulator/build/bin/crash_simulator build/bin/
cp ../crash_simulator/build/bin/coredump_handler build/bin/

# Lancer les tests
./build/bin/test_suite
```

## Dashboard Streamlit

```bash
export ANTHROPIC_API_KEY=sk-ant-...   # pour l'onglet AI Analysis
streamlit run dashboard/dashboard.py
# Ouvre : http://localhost:8501
# 5 onglets : Overview / Timeline / Details / AI Analysis / Core Files
```

## Sorties produites

| Fichier | Description |
|---------|-------------|
| `analyzer_output/analysis_report.csv` | CSV enrichi (ML + patterns + solutions) |
| `analyzer_output/analysis_report.csv.json` | Export JSON |
| `crash_analysis.db` | Base SQLite complète |

## Pipeline complet (simulateur + analyseur)

```
[crash_simulator]
  scenario.cfg
       │
       ├──► simulator_output/crash_report.csv
       └──► simulator_output/coredumps/core.<exe>.<pid>.<ts>
                         │
                         ▼
[input_analyzer]  ←── prend ces sorties
       │
       └──► crash_analyzer --cores ... --input ...
                         │
                         ├──► analyzer_output/analysis_report.csv
                         ├──► analyzer_output/analysis_report.csv.json
                         └──► crash_analysis.db
                                        │
                                        ▼
                              dashboard/dashboard.py
```
