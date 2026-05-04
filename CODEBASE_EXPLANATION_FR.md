# Système d'Analyse et de Simulation de Plantages - Explication Complète du Code

## Table des matières
1. [Vue d'ensemble du système](#vue-densemble-du-système)
2. [Architecture](#architecture)
3. [Projet 1 : Simulateur de plantages](#projet-1--simulateur-de-plantages)
4. [Projet 2 : Analyseur de plantages](#projet-2--analyseur-de-plantages)
5. [Flux de données](#flux-de-données)
6. [Exploration approfondie des composants](#exploration-approfondie-des-composants)
7. [Scripts et orchestration](#scripts-et-orchestration)
8. [Configuration](#configuration)

---

## Vue d'ensemble du système

Il s'agit d'un **système intelligent d'analyse et de simulation de plantages** conçu pour les environnements Linux embarqués. Il sert de plate-forme de recherche et de test qui :

1. **Génère** des plantages logiciels réalistes dans plus de 18 catégories
2. **Capture** les artefacts de plantage (vidages mémoire, métriques système)
3. **Analyse** les plantages en utilisant la reconnaissance de motifs et l'apprentissage automatique
4. **Propose** des solutions adaptées aux systèmes embarqués
5. **Visualise** les résultats via un tableau de bord web interactif

### Objectif principal
- **Simuler** des scénarios de défaillance réalistes pour les systèmes embarqués
- **Capturer** les plantages au niveau du système d'exploitation via les mécanismes du noyau Linux
- **Extraire** les informations légales des vidages mémoire
- **Analyser** les motifs pour identifier les causes profondes
- **Fournir** des solutions et recommandations exploitables

### Pile technologique
- **Langages** : C++17 (cœur), Python 3 (interface), Bash (orchestration)
- **Bases de données** : SQLite (légère, adaptée aux systèmes embarqués)
- **Outils** : GDB (débogage), Streamlit (framework web), Plotly (visualisation)
- **Plateforme** : Linux (intégration noyau via `/proc/sys/kernel/core_pattern`)

---

## Architecture

### Diagramme du système de haut niveau

```
┌──────────────────────────────────────────────────┐
│           PIPELINE COMPLET                       │
└──────────────────────────────────────────────────┘

Phase 1 : SIMULATION
┌──────────────────────┐
│ scenario.cfg         │
│ (crash_count=10,     │
│  intensity=7)        │
└──────────┬───────────┘
           ↓
┌──────────────────────────────────────┐
│ crash_simulator_project              │
│ ├─ Randomizer (sélectionne crash)   │
│ ├─ Simulator (déclenche crash)      │
│ └─ CrashTypes (18 catégories)       │
└──────────┬──────────────────────────┘
           ↓
    ┌──────────────┬──────────────┐
    ↓              ↓
crash_report.csv  core.* files
(métadonnées)     (vidages noyau)

Phase 2 : ORCHESTRATION
┌──────────────────────┐
│ input_analyzer       │
│ ou                   │
│ run_pipeline.sh      │
└──────────┬───────────┘
           ↓

Phase 3 : ANALYSE
┌────────────────────────────────────┐
│ crash_analyzer_project             │
│ ├─ CoreFileParser (GDB)           │
│ ├─ PatternMatcher (motifs)        │
│ ├─ MLAnalyzer (statistiques)      │
│ ├─ SolutionProposer (corrections) │
│ └─ DatabaseManager (SQLite)       │
└────────────┬──────────────────────┘
             ↓
    ┌────────────────────┬─────────────┐
    ↓                    ↓
analysis_report.csv  crash_analysis.db
(données enrichies)  (résultats)

Phase 4 : VISUALISATION
┌──────────────────────┐
│ dashboard.py         │
│ (Interface Streamlit)│
│ ├─ Vue d'ensemble    │
│ ├─ Chronologie       │
│ ├─ Heatmap sévérité  │
│ ├─ Insights IA       │
│ └─ Visionneuse Core  │
└──────────────────────┘
```

### Structure des deux projets principaux

```
test_separated/
├── crash_simulator_project/          ← Génère les plantages
│   ├── simulator/                    ← Logique de génération
│   │   ├── include/
│   │   │   ├── CrashTypes.hpp       ← 18 catégories
│   │   │   ├── Simulator.hpp        ← Orchestrateur principal
│   │   │   └── Randomizer.hpp       ← Sélection aléatoire
│   │   └── src/
│   │       ├── simulator_main.cpp   ← Point d'entrée
│   │       ├── Simulator.cpp        ← Implémentation
│   │       └── Randomizer.cpp       ← Implémentation
│   ├── scripts/
│   │   ├── run_pipeline.sh          ← Orchestration E2E
│   │   └── setup_coredump.sh        ← Configuration OS
│   └── scenario.cfg                 ← Configuration
│
└── crash_analyzer_project/          ← Analyse les plantages
    ├── analyzer/                    ← Moteur d'analyse principal
    │   ├── include/
    │   │   ├── CoreAnalyzer.hpp
    │   │   ├── CoreFileParser.hpp   ← Wrapper GDB
    │   │   ├── PatternMatcher.hpp   ← Reconnaissance
    │   │   ├── MLAnalyzer.hpp       ← Apprentissage automatique
    │   │   ├── SolutionProposer.hpp ← Générer corrections
    │   │   ├── DatabaseManager.hpp  ← Interface SQLite
    │   │   └── CSVExporter.hpp      ← Format sortie
    │   └── src/
    │       ├── main.cpp            ← Point d'entrée
    │       └── [implémentations]
    ├── coredump_handler/            ← Intégration noyau
    │   ├── inc/
    │   │   ├── CoreDump.hpp        ← Structure core
    │   │   ├── SystemMetrics.hpp   ← Collecte métriques
    │   │   └── BacktraceCollector.hpp
    │   └── src/
    │       ├── main.cpp           ← Point d'entrée
    │       └── [implémentations]
    ├── dashboard/
    │   └── dashboard.py           ← Interface web Streamlit
    ├── input_analyzer             ← Script shell bridge
    └── test/
        └── test_suite.cpp          ← Tests automatisés
```

---

## Projet 1 : Simulateur de plantages

### Objectif
Générer de manière autonome des plantages logiciels réalistes pour les tests et l'analyse. Aucune intervention manuelle requise.

### Composants

#### 1. **Simulator** (`Simulator.hpp` / `Simulator.cpp`)
Classe orchestratrice principale qui gère le processus de génération de plantage.

**Responsabilités clés :**
- Charger la configuration depuis `scenario.cfg`
- Itérer crash_count fois
- Pour chaque itération :
  - Demander au Randomizer de sélectionner un type de crash
  - Déclencher le crash
  - Enregistrer les métadonnées du crash
- Écrire les résultats en CSV et déclencher le vidage mémoire

**Méthodes clés :**
- `run()` - Boucle d'exécution principale
- `triggerCrash(CrashType type)` - Exécuter un crash spécifique
- `recordCrash(...)` - Écrire les métadonnées du crash en CSV
- `getRandomizer()` - Obtenir l'instance randomizer

**Structure de données :**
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
Sélecteur de crash pseudo-aléatoire avec intensité configurable.

**Responsabilités clés :**
- Maintenir l'état RNG interne avec seed
- Sélectionner un type de crash aléatoire parmi 18 catégories
- Appliquer la pondération d'intensité (échelle 1-10)
- Générer la profondeur de récursion en fonction de l'intensité

**Méthodes clés :**
- `getRandomCrashCategory()` - Retourne un CrashType aléatoire
- `setIntensity(int level)` - Définir l'intensité du crash
- `setSeed(uint32_t seed)` - Contrôler l'aléatoire

**Effet de l'intensité :**
- Niveau 1-3 : Plantages peu profonds (profondeur de récursion faible)
- Niveau 4-7 : Plantages moyens (récursion modérée)
- Niveau 8-10 : Plantages profonds (récursion élevée, pression mémoire élevée)

#### 3. **CrashTypes** (`CrashTypes.hpp`)
Définit les 18 catégories de plantage supportées.

**Plantages de mémoire :**
- `SEGMENTATION_FAULT` - Accès à la mémoire invalide
- `HEAP_CORRUPTION` - Corrompre les métadonnées du tas
- `STACK_OVERFLOW` - Épuiser l'espace de pile
- `USE_AFTER_FREE` - Accéder à la mémoire libérée
- `DOUBLE_FREE` - Libérer la même mémoire deux fois
- `STACK_BUFFER_OVERFLOW` - Débordement du buffer pile

**Plantages arithmétiques :**
- `DIVISION_BY_ZERO` - Division par zéro
- `RANDOM_MATH_FAULT` - Erreur arithmétique aléatoire

**Plantages système :**
- `DEADLOCK` - Créer un interblocage mutex
- `ILLEGAL_INSTRUCTION` - Exécuter une instruction invalide
- `ASSERTION_FAILURE` - Déclencher une assertion
- `ABORT` - Appeler abort()
- `KILL_SIGNAL` - Envoyer SIGKILL

**Plantages avancés :**
- `BUS_ERROR` - Accès à la mémoire mal aligné
- `SYSTEM_CALL_FAILURE` - Appel système échouant
- `ACCESS_VIOLATION` - Violation de privilèges
- `TIMEOUT` - Opération de longue durée
- `INVALID_HANDLE` - Poignée de ressource invalide

### Fichier de configuration (`scenario.cfg`)

```ini
# Fichier de configuration crash_simulator

# Nombre de plantages à générer par exécution
crash_count=10

# Niveau d'intensité du crash (1=bas, 10=élevé)
# Affecte la profondeur de récursion et la pression mémoire
intensity=7

# Activer la journalisation de la console
logging=true

# Répertoire de sortie pour les artefacts de crash
output_dir=simulator_output

# Nom du fichier CSV pour les métadonnées de crash
output_csv=crash_report.csv

# Délai entre les plantages (millisecondes)
delay_ms=300
```

### Format de sortie

**Fichier CSV : `crash_report.csv`**
```
timestamp,crash_category,seed,recursion_depth,description,signal_number
1234567890,SEGMENTATION_FAULT,42,3,Accès à 0x0,11
1234567891,HEAP_CORRUPTION,43,5,Corruption du tas,6
1234567892,STACK_OVERFLOW,44,10,Pile épuisée,11
...
```

**Fichiers core : `core.crash_simulator.{PID}.{TIMESTAMP}`**
- Format binaire généré par le noyau Linux
- Contient la mémoire du processus, les registres, les informations sur les threads
- Utilisé par GDB pour l'analyse légale

---

## Projet 2 : Analyseur de plantages

### Objectif
Analyser intelligemment les artefacts de crash en utilisant GDB, la reconnaissance de motifs et l'apprentissage automatique pour extraire des informations et proposer des solutions.

### Trois exécutables principaux

#### 1. **crash_analyzer** - Moteur d'analyse principal

**Point d'entrée :** `analyzer/src/main.cpp`

**Signature de commande :**
```bash
crash_analyzer --cores <core_dir> \
               --input <csv_file> \
               --output <output_dir> \
               --db <database_path> \
               --binary <binary_path>
```

**Paramètres :**
- `--cores` - Répertoire contenant les fichiers de vidage mémoire
- `--input` - Chemin vers crash_report.csv du simulateur
- `--output` - Où écrire les résultats de l'analyse
- `--db` - Chemin de la base de données SQLite pour stocker les résultats
- `--binary` - Chemin vers le binaire planté (pour la recherche de symboles GDB)

### Composants principaux

#### 1. **CoreAnalyzer** (`CoreAnalyzer.hpp` / `CoreAnalyzer.cpp`)
Orchestrateur maître qui coordonne toutes les étapes d'analyse.

**Responsabilités :**
1. Charger les données de crash du CSV
2. Pour chaque enregistrement de crash :
   - Analyser le fichier core (extraire backtrace, registres, signal)
   - Appliquer la reconnaissance de motifs
   - Exécuter l'analyse ML
   - Générer des solutions
   - Stocker les résultats dans la base de données
3. Exporter un CSV et JSON enrichis

**Méthodes clés :**
- `analyzeCrashes(...)` - Pipeline d'analyse principal
- `processCoreDump(corepath)` - Analyse d'un seul crash
- `exportResults(...)` - Écrire les sorties

#### 2. **CoreFileParser** (`CoreFileParser.hpp` / `CoreFileParser.cpp`)
Wrapper GDB qui extrait les informations légales des fichiers core.

**Responsabilités :**
- Exécuter GDB de manière non-interactive sur les fichiers core
- Extraire la backtrace (pile d'appels complète)
- Extraire les registres (état du CPU au moment du crash)
- Extraire les informations de signal (SIGSEGV, SIGABRT, etc.)
- Extraire la liste des threads et les backtraces des threads
- Analyser les mappages mémoire

**Intégration GDB :**
```bash
gdb --batch --quiet \
    --ex "file <binary>" \
    --ex "core <core_file>" \
    --ex "bt full" \
    --ex "info threads" \
    --ex "registers" \
    <binary>
```

**Structure de sortie :**
```cpp
struct CoreFileInfo {
  std::string core_path;
  std::string binary_path;
  std::string crash_signal;        // ex : "SIGSEGV"
  int signal_number;               // 11
  unsigned long fault_address;     // Adresse mémoire
  std::string timestamp;
  
  std::vector<ThreadInfo> threads;
  struct ThreadInfo {
    int thread_id;
    std::vector<StackFrame> frames;  // Pile d'appels
    struct StackFrame {
      std::string function_name;
      std::string file_name;
      int line_number;
      std::string address;
    };
    std::map<std::string, std::string> registers;
  };
  
  std::string top_function;        // Fonction la plus récente
  std::string top_file;
  int top_line;
  std::string raw_backtrace;       // Sortie GDB complète
};
```

#### 3. **PatternMatcher** (`PatternMatcher.hpp` / `PatternMatcher.cpp`)
Moteur de reconnaissance de motifs pour l'analyse de crash.

**6 motifs intégrés pour les systèmes embarqués :**

1. **Motif de risque mémoire**
   - Détecte : SIGSEGV, SEGMENTATION_FAULT
   - Mots-clés : "pointeur nul", "accès refusé", "adresse invalide"
   - Niveau de risque : CRITIQUE
   - Solution : Ajouter des vérifications nulles, validation des limites

2. **Motif de pression pile**
   - Détecte : STACK_OVERFLOW, STACK_BUFFER_OVERFLOW
   - Mots-clés : "pile", "buffer", "débordement"
   - Niveau de risque : ÉLEVÉ (critique pour embarqué)
   - Solution : Réduire l'utilisation de la pile, utiliser l'allocation statique

3. **Motif de fuite ressource**
   - Détecte : Allocations répétées dans la backtrace
   - Mots-clés : "malloc", "allouer", "nouveau"
   - Niveau de risque : MOYEN
   - Solution : Ajouter du code de nettoyage, utiliser RAII

4. **Motif de synchronisation**
   - Détecte : DEADLOCK, plantages multi-threadés
   - Mots-clés : "verrou", "mutex", "thread"
   - Niveau de risque : CRITIQUE
   - Solution : Revoir l'ordre de verrouillage, utiliser des délais d'expiration

5. **Motif de faute arithmétique**
   - Détecte : DIVISION_BY_ZERO, FLOATING_POINT_ERROR
   - Mots-clés : "division", "math", "zéro"
   - Niveau de risque : MOYEN
   - Solution : Ajouter une validation d'entrée

6. **Motif de contrainte système**
   - Détecte : OOM, limitation CPU, épuisement des ressources
   - Mots-clés : "mémoire", "ressource", "limite"
   - Niveau de risque : ÉLEVÉ
   - Solution : Profiler la mémoire, optimiser les algorithmes

**Notation de confiance :**
- 1.0 = Correspondance exacte (ex : nom de fonction contient "divide_by_zero")
- 0.7-0.99 = Correspondance forte (ex : backtrace contient "malloc")
- 0.4-0.7 = Correspondance faible (ex : signal seul)
- 0.0-0.4 = Pas de correspondance

**Méthodes clés :**
- `analyze(CoreFileInfo&)` - Analyser le crash
- `scorePattern(...)` - Calculer la confiance (0-1.0)
- `getRecommendation()` - Obtenir la solution basée sur motif

#### 4. **MLAnalyzer** (`MLAnalyzer.hpp` / `MLAnalyzer.cpp`)
Apprentissage automatique statistique pour l'analyse de crash.

**Techniques ML :**

1. **Analyse de fréquence**
   - Compter les occurrences de type de crash
   - Calculer les pourcentages
   - Identifier les types de crash les plus courants

2. **Extraction de mots-clés**
   - Analyser la backtrace pour les noms de fonctions
   - Extraire les symboles du vidage mémoire
   - Construire une carte de fréquence

3. **Détection de similitude**
   - Comparer le nouveau crash aux plantages historiques
   - Calculer le score de similitude (0-1.0)
   - Suggérer les solutions précédentes

4. **Analyse prédictive**
   - Estimer la probabilité de plantages similaires
   - Prédire la fenêtre de temps de crash
   - Estimer la sévérité d'impact

**Méthodes clés :**
- `analyzeFrequency(...)` - Fréquence de type de crash
- `extractKeywords(...)` - Obtenir les symboles importants
- `findSimilarCrashes(...)` - Trouver les correspondances historiques
- `getPrediction()` - Motif de crash prédit

#### 5. **SolutionProposer** (`SolutionProposer.hpp` / `SolutionProposer.cpp`)
Générer les corrections et recommandations exploitables.

**Catégories de solutions :**

1. **Actions immédiates** (Faire maintenant)
   - Ajouter des vérifications d'assertion
   - Valider les paramètres d'entrée
   - Ajouter des vérifications nulles
   - Exemple : `if (ptr == NULL) return ERROR;`

2. **Mesures préventives** (Correction de conception)
   - Reconcevoir l'architecture
   - Supprimer les motifs non sûrs
   - Refactoriser les structures de données
   - Exemple : Utiliser des tableaux de taille fixe au lieu de l'allocation dynamique

3. **Solutions spécifiques à l'embarqué** (Ressources conscientes)
   - Optimiser pour la RAM limitée
   - Optimiser pour la pile limitée
   - Réduire les changements de contexte
   - Utiliser l'allocation statique
   - Exemple : Pré-allouer les objets au démarrage

4. **Surveillance et tests**
   - Ajouter la journalisation de débogage
   - Ajouter les chiens de garde
   - Ajouter les tests unitaires
   - Exemple : Profilage mémoire périodique

**Niveaux de sévérité :**
- CRITIQUE - Corriger immédiatement (mémoire/interblocage)
- ÉLEVÉ - Corriger bientôt (fuites ressources)
- MOYEN - Corriger quand le temps permet (cas limites)
- BAS - Optimisation future

**Temps de correction estimé :**
- CRITIQUE : 1-4 heures
- ÉLEVÉ : 4-8 heures
- MOYEN : 8-16 heures
- BAS : 16+ heures

**Méthodes clés :**
- `generateSolution(CoreFileInfo&, AnalysisResult&)` - Créer correction
- `getSeverity()` - Retourner le niveau de sévérité
- `getEstimatedFixTime()` - Heures estimées

#### 6. **DatabaseManager** (`DatabaseManager.hpp` / `DatabaseManager.cpp`)
Interface SQLite pour le stockage persistant.

**Schéma de base de données :**

```sql
CREATE TABLE crashes (
  id INTEGER PRIMARY KEY,
  timestamp TEXT,
  crash_type TEXT,
  signal_number INTEGER,
  fault_address TEXT,
  backtrace TEXT,
  ml_confidence REAL,        -- 0.0 à 1.0
  pattern_match TEXT,
  solution_text TEXT,
  severity_level TEXT,       -- CRITICAL/HIGH/MEDIUM/LOW
  estimated_fix_time INT,    -- heures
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

**Méthodes clés :**
- `connect(path)` - Se connecter à la base de données
- `insertCrashRecord(...)` - Stocker l'analyse du crash
- `querySimilarCrashes(...)` - Trouver les plantages similaires
- `exportToCSV(...)` - Exporter tous les enregistrements

#### 7. **CSVExporter** (`CSVExporter.hpp` / `CSVExporter.cpp`)
Exporter les résultats d'analyse en formats structurés.

**Fichiers de sortie :**

1. **analysis_report.csv** - Analyse enrichie
```
timestamp,crash_type,confidence,severity,solution,estimated_hours
1234567890,SEGMENTATION_FAULT,0.95,CRITICAL,"Ajouter des vérifications nulles",2
1234567891,HEAP_CORRUPTION,0.87,HIGH,"Revoir l'allocateur",4
```

2. **analysis_report.csv.json** - Format structuré
```json
{
  "crashes": [
    {
      "timestamp": 1234567890,
      "type": "SEGMENTATION_FAULT",
      "confidence": 0.95,
      "severity": "CRITICAL",
      "solution": "Ajouter des vérifications nulles",
      "ml_analysis": {...},
      "pattern_match": {...}
    }
  ]
}
```

**Méthodes clés :**
- `exportToCSV(...)` - Écrire CSV
- `exportToJSON(...)` - Écrire JSON
- `formatRecord(...)` - Formater un enregistrement unique

### Pipeline d'analyse (Étape par étape)

```
POUR CHAQUE enregistrement de crash dans crash_report.csv :

1. ANALYSE DE FICHIER CORE
   ├─ Lire la ligne CSV (timestamp, catégorie, signal)
   ├─ Localiser le fichier core : core.simulator.{PID}.{timestamp}
   ├─ Exécuter GDB pour extraire :
   │  ├─ Backtrace (pile d'appels complète)
   │  ├─ Registres (état du CPU)
   │  ├─ Threads (info multi-thread)
   │  └─ Détails du signal (adresse de faute)
   └─ Retourner la structure CoreFileInfo

2. RECONNAISSANCE DE MOTIFS
   ├─ Faire correspondre le signal de crash aux motifs
   ├─ Analyser la backtrace pour les mots-clés
   ├─ Calculer la confiance (0.0-1.0)
   ├─ Identifier la catégorie de motif
   └─ Retourner le résultat PatternMatch

3. ANALYSE ML
   ├─ Analyse de fréquence (distribution de type)
   ├─ Extraction de mots-clés (de la backtrace)
   ├─ Recherche de similitude (comparer à l'historique)
   ├─ Calculer le score de confiance ML
   └─ Retourner le résultat MLAnalysisResult

4. GÉNÉRATION DE SOLUTION
   ├─ Déterminer la sévérité (CRITICAL/HIGH/MEDIUM/LOW)
   ├─ Générer les actions immédiates
   ├─ Générer les mesures préventives
   ├─ Générer les solutions spécifiques à l'embarqué
   ├─ Estimer le temps de correction
   └─ Retourner SolutionProposal

5. STOCKAGE EN BASE DE DONNÉES
   ├─ Créer un enregistrement de crash avec :
   │  ├─ Backtrace
   │  ├─ Confiance ML
   │  ├─ Correspondance de motif
   │  ├─ Texte de solution
   │  └─ Niveau de sévérité
   └─ Stocker dans SQLite

6. EXPORT DES RÉSULTATS
   ├─ Écrire CSV enrichi
   ├─ Écrire le fichier sidecar JSON
   └─ Générer le rapport
```

#### 2. **coredump_handler** - Intégration du système d'exploitation

**Point d'entrée :** `coredump_handler/src/main.cpp`

**Objectif :**
Enregistré en tant que récepteur de vidage mémoire du noyau Linux. Quand un processus plante, le noyau canalise les données core vers ce gestionnaire.

**Enregistrement :**
```bash
echo "|/chemin/complet/vers/coredump_handler %P %u %g %s %t %h %e" \
    | sudo tee /proc/sys/kernel/core_pattern
```

**Paramètres transmis par le noyau :**
- `%P` - PID
- `%u` - UID
- `%g` - GID
- `%s` - Numéro de signal
- `%t` - Timestamp
- `%h` - Nom d'hôte
- `%e` - Nom exécutable

**Responsabilités clés :**
1. Lire les données de core brutes depuis stdin (canal noyau)
2. Valider le vidage mémoire (vérifier le nombre magique)
3. Sauvegarder dans `coredumps/core.{exe}.{pid}.{timestamp}`
4. Collecter les métriques système au moment du crash
5. Écrire le fichier sidecar de métadonnées JSON
6. Optionnellement déclencher l'analyseur immédiatement

**Composants clés :**

- **CoreDump** - Structure de données de vidage mémoire
  - Lire depuis stdin
  - Valider la clé magique (0xDEADBEEF)
  - Sauvegarder sur disque
  - Calculer la taille/hash

- **SystemMetrics** - Snapshot système au moment du crash
  - Utilisation du CPU
  - Utilisation mémoire
  - Statistiques E/S
  - Moyenne de charge
  - Nombre de threads

- **BacktraceCollector** - Backtrace multi-plateforme
  - Linux : Utiliser la bibliothèque `unwind` ou GDB
  - Windows : Utiliser l'API Windows
  - Collecter les cadres de pile
  - Résoudre les symboles

**Sortie :**
```
coredumps/
├── core.crash_simulator.474179.1776875190
├── core.crash_simulator.474179.1776875190.json
├── core.crash_simulator.474589.1776875276
└── core.crash_simulator.474589.1776875276.json
```

**Exemple de métadonnées JSON :**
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

#### 3. **test_suite** - Tests automatisés

**Point d'entrée :** `test/test_suite.cpp`

**Objectif :**
Valider la logique de l'analyseur et la précision de la détection de crash.

**Catégories de test :**

1. **Validation pré-crash**
   - Vérifier l'initialisation du générateur de crash
   - Vérifier les types de crash définis
   - Valider l'ensemencement du randomizer

2. **Détection de crash**
   - Vérifier que les fichiers core sont générés
   - Vérifier le format CSV
   - Valider les numéros de signal

3. **Validation post-analyse**
   - Vérifier l'intégration GDB
   - Vérifier la reconnaissance de motifs
   - Valider la notation ML
   - Tester la génération de solution

4. **Tests de base de données**
   - Vérifier la création du schéma
   - Tester l'insertion d'enregistrement
   - Valider les requêtes
   - Tester l'intégrité des données

---

## Scripts et orchestration

### 1. **input_analyzer** - Script shell bridge

**Emplacement :** `crash_analyzer_project/input_analyzer`

**Objectif :** Connecter la sortie du simulateur à l'analyseur avec des paramètres par défaut intelligents

**Utilisation :**
```bash
./input_analyzer <cores_dir> [csv_file] [output_dir] [db_path] [binary]
```

**Paramètres :**
- `cores_dir` - Répertoire avec fichiers de vidage mémoire (requis)
- `csv_file` - Chemin vers crash_report.csv (optionnel)
- `output_dir` - Répertoire de sortie (optionnel)
- `db_path` - Chemin de la base de données SQLite (optionnel)
- `binary` - Chemin vers le binaire planté (optionnel)

**Logique :**
1. Valider l'existence du répertoire cores
2. Localiser le binaire `crash_analyzer` :
   - Rechercher `build/bin/crash_analyzer`
   - Rechercher dans PATH
   - Utiliser le chemin absolu si fourni
3. Compter les fichiers core dans le répertoire
4. Construire la commande avec les paramètres
5. Exécuter l'analyseur
6. Vérifier le code de sortie
7. Signaler le succès/l'échec
8. Afficher les fichiers de sortie

### 2. **run_pipeline.sh** - Orchestration complète end-to-end

**Emplacement :** `crash_simulator_project/scripts/run_pipeline.sh`

**Objectif :** Flux de travail complet de la compilation au tableau de bord

**Flux de travail complet :**

```bash
# Étape 0 : Configuration du système d'exploitation
ulimit -c unlimited          # Activer les vidages mémoire illimités
mkdir -p simulator_output
mkdir -p coredumps

# Étape 1 : Compiler tous les projets
cmake -B build
make -C build -j$(nproc)     # Compilation parallèle
# Génère : crash_simulator, crash_analyzer, coredump_handler, test_suite

# Étape 2 : Configurer le gestionnaire de vidage mémoire
./scripts/setup_coredump.sh  # Enregistrer le gestionnaire avec le noyau

# Étape 3 : Exécuter le simulateur
./build/bin/crash_simulator --config scenario.cfg
# Sorties : crash_report.csv + core.* fichiers

# Étape 4 : Exécuter l'analyseur
./input_analyzer ./simulator_output/coredumps crash_report.csv
# Sorties : analysis_report.csv + crash_analysis.db

# Étape 5 : Exécuter les tests
./build/bin/test_suite       # Valider le pipeline

# Étape 6 : Lancer le tableau de bord (Optionnel)
streamlit run dashboard/dashboard.py
# Ouvre l'interface web sur localhost:8501
```

### 3. **setup_coredump.sh** - Configuration du noyau

**Objectif :** Enregistrer coredump_handler comme récepteur de vidage mémoire système

**Actions :**
```bash
# Activer les vidages mémoire illimités
ulimit -c unlimited

# Enregistrer le gestionnaire (nécessite root/sudo)
echo "|/chemin/complet/vers/coredump_handler %P %u %g %s %t %h %e" \
    | sudo tee /proc/sys/kernel/core_pattern

# Vérifier la configuration
cat /proc/sys/kernel/core_pattern
```

---

## Configuration

### scenario.cfg - Configuration du simulateur

```ini
# Fichier de configuration crash_simulator

# Nombre de plantages à générer en une seule exécution
crash_count=10

# Niveau d'intensité du crash (1=bas, 10=élevé)
# Affecte la profondeur de récursion et la pression mémoire
intensity=7

# Activer la journalisation de la console
logging=true

# Répertoire de sortie pour les artefacts de crash
output_dir=simulator_output

# Nom du fichier CSV pour les métadonnées de crash
output_csv=crash_report.csv

# Délai entre les plantages (millisecondes)
delay_ms=300

# Seed aléatoire (optionnel, pour la reproductibilité)
# seed=12345
```

### Configuration de compilation (CMakeLists.txt)

**Projet Simulateur :**
```cmake
cmake_minimum_required(VERSION 3.14)
project(CrashSimulator)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -O2")

add_executable(crash_simulator simulator/src/simulator_main.cpp ...)
target_link_libraries(crash_simulator pthread)
```

**Projet Analyseur :**
```cmake
cmake_minimum_required(VERSION 3.14)
project(CrashAnalyzer)

set(CMAKE_CXX_STANDARD 17)

# Lier les bibliothèques requises
find_package(Threads REQUIRED)
find_package(SQLite3 REQUIRED)

add_executable(crash_analyzer analyzer/src/main.cpp ...)
target_link_libraries(crash_analyzer
    Threads::Threads
    SQLite::SQLite3
    dl              # Pour l'intégration GDB
)

add_executable(coredump_handler coredump_handler/src/main.cpp ...)
add_executable(test_suite test/test_suite.cpp ...)
```

---

## Exemples de flux de données

### Exemple 1 : Détection de corruption mémoire

```
1. SIMULATEUR
   └─ scenario.cfg : crash_count=10, intensity=7
   └─ Crash #3 : Randomizer sélectionne HEAP_CORRUPTION
   └─ Simulator::triggerCrash(HEAP_CORRUPTION)
   └─ Le noyau Linux génère un vidage mémoire
   
2. SORTIE
   └─ crash_report.csv :
      "1234567892,HEAP_CORRUPTION,44,5,Corruption du tas,6"
   └─ core.crash_simulator.474179.1776875190 (binaire)

3. ANALYSEUR ANALYSE
   └─ CoreFileParser::parse() exécute GDB
   └─ Sortie GDB :
      "#0 0x7f1234567890 dans malloc_consolidate () ..."
      "#1 0x7f1234567888 dans free () ..."
      "#2 0x40001234 dans corruptHeap () à simulator.cpp:345"
   
4. RECONNAISSANCE DE MOTIFS
   └─ Backtrace contient "free", "malloc"
   └─ Signal = SIGABRT (typique pour corruption de tas)
   └─ PatternMatcher : Correspond au "Motif de fuite ressource"
   └─ Confiance : 0.92

5. ANALYSE ML
   └─ Extraction de mots-clés : ["malloc", "free", "heap"]
   └─ Fréquence : 3 plantages similaires dans l'historique
   └─ Confiance ML : 0.88

6. GÉNÉRATION DE SOLUTION
   └─ Sévérité : ÉLEVÉE
   └─ Immédiate : "Ajouter des vérifications de validation du tas"
   └─ Préventive : "Utiliser un allocateur mémoire personnalisé avec protections"
   └─ Embarqué : "Pré-allouer des pools de taille fixe au démarrage"
   └─ Temps de correction estimé : 6 heures

7. STOCKAGE EN BASE DE DONNÉES
   └─ Insérer l'enregistrement de crash avec toutes les informations ci-dessus

8. EXPORT
   └─ analysis_report.csv :
      "1234567892,HEAP_CORRUPTION,0.92,HIGH,'Ajouter des vérifications',6"
```

### Exemple 2 : Détection de débordement de pile

```
1. SIMULATEUR
   └─ Crash : STACK_OVERFLOW avec intensity=9
   └─ Résultat : L'appel de fonction récursive épuise la pile

2. VIDAGE MÉMOIRE
   └─ Signal : SIGSEGV (11)
   └─ Adresse de faute : 0x7fffffff0000 (limite de pile)

3. BACKTRACE GDB
   └─ #0-#1000+ : recursiveFunction() appelée 1000+ fois
   └─ La trace de pile montre la même fonction à répétition

4. RECONNAISSANCE DE MOTIFS
   └─ Signal : SIGSEGV avec adresse de pile
   └─ Backtrace : Même fonction dans tous les cadres
   └─ PatternMatcher : Correspond au "Motif de pression pile"
   └─ Confiance : 0.99 (pratiquement certain)

5. ANALYSE ML
   └─ Mot-clé : "récursion", "pile"
   └─ Historique similaire : 5 débordements de pile précédents
   └─ Similitude : 0.94

6. SOLUTION (FOCUS EMBARQUÉ)
   └─ Sévérité : CRITIQUE (les systèmes embarqués ont des piles minuscules)
   └─ Immédiate : "Ajouter un compteur de profondeur de récursion"
   └─ Préventive : "Convertir la récursion en itération"
   └─ Embarqué : "Allouer les buffers temporaires du heap, pas de la pile"
   └─ Temps de correction estimé : 4 heures

7. SORTIE
   └─ Enregistrement CSV marqué CRITIQUE avec recommandations embarquées
   └─ Le tableau de bord le met en évidence comme dangereux pour les systèmes embarqués
```

---

## Concepts clés

### Considération des systèmes embarqués
Ce système est spécifiquement conçu pour **Linux embarqué** où :
- **La pile est limitée** (souvent 64KB-1MB vs 8MB sur bureau)
- **La mémoire est limitée** (64MB-512MB au total)
- **Les garanties en temps réel importent** (pas de pauses de garbage collection)
- **La fiabilité est critique** (pas de seconde chance en production)

Les solutions sont adaptées en conséquence :
- Éviter l'allocation dynamique (utiliser les pools statiques)
- Minimiser l'utilisation de la pile (préférer l'allocation heap)
- Concevoir pour la récupération en cas de défaillance (chiens de garde, surveillance)
- Profiler en amont (détecter les problèmes de ressources avant le déploiement)

### Niveaux de confiance de l'analyse de crash
- **0.9-1.0** : Diagnostic définitif (agir immédiatement)
- **0.7-0.9** : Confiance élevée (diagnostic probable, vérifier)
- **0.5-0.7** : Confiance moyenne (diagnostic possible, enquêter)
- **0.0-0.5** : Confiance faible (incertain, besoin de plus de données)

### Impact de la sévérité sur le pipeline
- **CRITIQUE** : Bloque le déploiement, corriger avant la sortie
- **ÉLEVÉ** : Devrait corriger avant la prochaine sortie
- **MOYEN** : Corriger quand c'est pratique
- **BAS** : Amélioration/optimisation

---

## Résumé

Ce codebase implémente une **plate-forme de recherche complète d'analyse de crash** :

| Composant | Objectif | Technologie |
|-----------|----------|-----------|
| crash_simulator | Générer des plantages | C++17, signaux Linux |
| CoreFileParser | Extraire les éléments de preuve | Intégration GDB |
| PatternMatcher | Reconnaître les motifs | Bibliothèque motifs, regex |
| MLAnalyzer | Analyse statistique | Fréquence, similitude |
| SolutionProposer | Générer des corrections | Base de connaissances |
| DatabaseManager | Stockage persistant | SQLite3 |
| dashboard.py | Visualisation | Streamlit, Plotly |

**Le pipeline permet :**
1. Tests de crash systématiques et reproductibles
2. Collecte automatique des artefacts de crash
3. Analyse légale intelligente
4. Recommandations exploitables
5. Suivi et corrélation historiques
6. Informations spécifiques aux systèmes embarqués

Ce système peut être utilisé pour :
- **Ingénierie de fiabilité** : Identifier le code fragile
- **Tests de systèmes embarqués** : Stress test avec scénarios réalistes
- **Recherche** : Étudier les motifs de crash et les stratégies de récupération
- **Formation** : Apprendre l'analyse de crash et les techniques de débogage
