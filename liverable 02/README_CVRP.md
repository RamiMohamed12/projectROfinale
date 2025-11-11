# Guide d'Utilisation - Solveurs CVRP

**Date**: 10 Novembre 2025  
**Projet**: Résolution du CVRP (Capacitated Vehicle Routing Problem)  
**Objectif**: Gap < 7% par rapport aux solutions optimales

---

## 📋 Vue d'Ensemble

Ce projet implémente **deux solveurs CVRP** de complexité croissante:

### 1. **Etape_03_CVRP_Simple.ipynb** - Algorithme Baseline
- **Objectif**: Établir une baseline de comparaison
- **Algorithme**: Greedy (Nearest Neighbor) + 2-opt intra-route
- **Gap attendu**: 15-20%
- **Temps d'exécution**: < 5 secondes
- **Usage**: Référence pour mesurer l'amélioration

### 2. **Etape_04_CVRP_Advanced.ipynb** - Algorithme Avancé
- **Objectif**: Gap < 7% (Grade A)
- **Algorithme**: Savings + VND + Simulated Annealing + Tabu
- **Gap attendu**: 2-6%
- **Temps d'exécution**: 30-60 secondes
- **Usage**: Solution de production

---

## 🚀 Démarrage Rapide

### Prérequis
```bash
# Python 3.8+
pip install numpy jupyter
```

### Exécution Simple (Baseline)
```bash
cd "liverable 02"
jupyter notebook Etape_03_CVRP_Simple.ipynb
# Exécuter toutes les cellules (Ctrl+A puis Shift+Enter)
```

### Exécution Avancée (Grade A)
```bash
cd "liverable 02"
jupyter notebook Etape_04_CVRP_Advanced.ipynb
# Exécuter toutes les cellules
```

---

## 📊 Différences entre les Deux Approches

| Caractéristique | Simple (Baseline) | Avancé (Grade A) |
|----------------|-------------------|------------------|
| **Construction initiale** | Nearest Neighbor | Clarke-Wright Savings |
| **Opérateurs locaux** | 2-opt seulement | Relocate + Exchange + 2-opt |
| **Métaheuristique** | ❌ Aucune | ✅ SA + Tabu |
| **Intensification** | ❌ Non | ✅ Oui (Tabu) |
| **Diversification** | ❌ Non | ✅ Oui (SA) |
| **Gap typique** | 15-20% | 2-6% |
| **Temps** | < 5s | 30-60s |
| **Complexité code** | ~300 lignes | ~600 lignes |

---

## 🧠 Algorithme Simple - Détails

### Phase 1: Construction Greedy
```
POUR chaque véhicule k:
    route ← [dépôt]
    charge ← 0
    
    TANT QUE clients non visités existent:
        Trouver client le plus proche qui respecte capacité
        SI trouvé:
            Ajouter à route
            charge += demande(client)
        SINON:
            Terminer cette route
    
    route ← route + [dépôt]
```

**Complexité**: O(n²) où n = nombre de clients

### Phase 2: Local Search (2-opt)
```
POUR chaque route:
    improved ← VRAI
    TANT QUE improved:
        improved ← FAUX
        POUR i de 1 à n-2:
            POUR j de i+1 à n-1:
                nouvelle_route ← inverser(route, i, j)
                SI coût(nouvelle) < coût(route):
                    route ← nouvelle
                    improved ← VRAI
```

**Complexité**: O(n³) par route

---

## 🎯 Algorithme Avancé - Détails

### Phase 1: Savings Algorithm (Clarke-Wright)

**Économie de fusion**:
$$s_{ij} = d_{0i} + d_{0j} - d_{ij}$$

```
1. Créer route par client: [0, i, 0] pour tout i
2. Calculer savings s_ij pour toutes paires (i,j)
3. Trier savings par ordre décroissant
4. POUR chaque (s_ij, i, j):
     SI i et j aux extrémités de routes différentes:
       SI fusion respecte capacité:
         Fusionner routes
```

**Avantage**: Meilleure solution initiale (~10% mieux que Greedy)

### Phase 2: Variable Neighborhood Descent (VND)

**Opérateurs multiples** appliqués séquentiellement:

1. **Relocate**: Déplacer client d'une route à une autre
   - Complexité: O(n² × m) où m = nombre de routes
   
2. **Exchange**: Échanger deux clients entre routes
   - Complexité: O(n²)
   
3. **2-opt**: Inverser segment dans une route
   - Complexité: O(n² × m)

**Stratégie VND**:
```
improved ← VRAI
TANT QUE improved:
    improved ← FAUX
    
    SI Relocate améliore:
        Appliquer Relocate
        improved ← VRAI
    SINON SI Exchange améliore:
        Appliquer Exchange
        improved ← VRAI
    SINON SI 2-opt améliore:
        Appliquer 2-opt
        improved ← VRAI
```

### Phase 3: Simulated Annealing + Tabu

**Température initiale adaptative**:
```python
deltas = [|coût(voisin) - coût(current)| for _ in range(50)]
T_0 = -moyenne(deltas) / ln(0.8)
```

**Critère Metropolis**:
$$P(\text{accepter}) = \begin{cases} 
1 & \text{si } \Delta < 0 \\
e^{-\Delta / T} & \text{sinon}
\end{cases}$$

**Liste Tabu**:
- Taille: 20 mouvements récents
- Critère d'aspiration: Accepter si meilleur que best global
- Hash de solution: Signature des routes pour comparaison rapide

**Refroidissement géométrique**:
```
T_{k+1} = α × T_k    où α = 0.95
```

---

## 📈 Résultats Attendus

### Instance A-n32-k5 (32 nœuds, 5 véhicules, optimal = 784)

#### Algorithme Simple
```
Distance moyenne: ~920
Gap moyen: ~17%
Temps: 2-3 secondes
Routes: 5-6 véhicules
```

#### Algorithme Avancé
```
Distance moyenne: ~810
Gap moyen: 3-4%
Temps: 25-35 secondes
Routes: 5 véhicules
```

### Instance X-n101-k25 (101 nœuds, 25 véhicules)

#### Algorithme Simple
```
Gap attendu: 18-22%
Temps: 10-15 secondes
```

#### Algorithme Avancé
```
Gap attendu: 4-6%
Temps: 50-60 secondes
```

---

## 🔧 Paramètres Configurables

### Algorithme Avancé - Paramètres Clés

```python
# Dans HybridMetaheuristic.__init__()
time_limit = 60              # Temps max en secondes
tabu_list_size = 20          # Taille liste tabu
alpha = 0.95                 # Taux de refroidissement
iterations_per_temp = 100    # Itérations par température

# Dans IntensiveLocalSearch.improve()
max_iterations = 50          # Itérations VND max
```

### Ajustement pour Grandes Instances (> 200 nœuds)

```python
# Augmenter temps
solver = AdvancedCVRPSolver(instance, time_limit=120)

# Réduire iterations VND pour gagner du temps
local_search.improve(solution, max_iterations=30)
```

---

## 📊 Interprétation des Résultats

### Gap Calculation
```
Gap (%) = 100 × (Distance_obtenue - Distance_optimale) / Distance_optimale
```

### Critères de Succès
- ✅ **Grade A**: Gap moyen < 7%
- ✅ **Faisabilité**: Toutes routes respectent capacité
- ✅ **Stabilité**: Écart-type des gaps < 2%

### Exemple de Sortie
```
============================================================
RÉSULTATS - A-n32-k5
============================================================
Distance obtenue: 812.45
Distance optimale: 784.00
Gap: 3.63%
Routes utilisées: 5/5
Temps: 28.34s
============================================================

✅ SUCCÈS: Gap < 7% - Objectif Grade A atteint!
```

---

## 🐛 Débogage et Problèmes Courants

### Problème 1: Gap > 7%

**Causes possibles**:
1. Temps limite trop court
2. Stagnation locale (SA bloqué)
3. Paramètres non optimaux

**Solutions**:
```python
# 1. Augmenter temps
solver = AdvancedCVRPSolver(instance, time_limit=90)

# 2. Augmenter température initiale
# Dans _initialize_temperature(), changer:
return -avg_delta / math.log(0.9)  # Au lieu de 0.8

# 3. Plus d'itérations VND
local_search.improve(solution, max_iterations=100)
```

### Problème 2: Solution Infaisable

**Symptôme**: `solution.is_feasible() = False`

**Vérification**:
```python
for i, route in enumerate(solution.routes):
    if not route.is_feasible(instance.capacity):
        print(f"Route {i} viole capacité:")
        print(f"  Charge: {route.total_demand}/{instance.capacity}")
```

**Cause**: Bug dans opérateur Relocate/Exchange

### Problème 3: Temps d'Exécution Excessif

**Solutions**:
1. Réduire `iterations_per_temp` dans SA
2. Réduire `max_iterations` dans VND
3. Early stopping si pas d'amélioration après N itérations

---

## 📝 Tests Statistiques

### Run Multiple Tests
```python
num_runs = 20
results = []

for run in range(num_runs):
    random.seed(42 + run)
    np.random.seed(42 + run)
    
    instance = parse_vrp_file(instance_path)
    solver = AdvancedCVRPSolver(instance, time_limit=30)
    solution = solver.solve()
    gap = solver.calculate_gap(optimal_cost)
    
    results.append({'gap': gap, 'distance': solution.total_distance})

# Statistiques
gaps = [r['gap'] for r in results]
print(f"Gap moyen: {np.mean(gaps):.2f}%")
print(f"Gap min: {np.min(gaps):.2f}%")
print(f"Gap max: {np.max(gaps):.2f}%")
print(f"Écart-type: {np.std(gaps):.2f}%")
```

### Validation Grade A
```python
if np.mean(gaps) < 7.0 and np.std(gaps) < 2.0:
    print("✅ Grade A validé!")
else:
    print("⚠️ Amélioration nécessaire")
```

---

## 🎓 Concepts Théoriques

### Pourquoi Savings > Greedy?

**Greedy (Nearest Neighbor)**:
- Myopique: Ne regarde qu'un pas en avant
- Ignore structure globale du problème
- Tendance à créer routes déséquilibrées

**Savings (Clarke-Wright)**:
- Global: Considère économies de toutes paires
- Exploitation de la géométrie du problème
- Routes plus équilibrées naturellement

### Pourquoi VND > Single Operator?

**Single operator (2-opt)**:
- Exploration limitée du voisinage
- Bloqué dans optima locaux rapidement

**VND (Multiple operators)**:
- Exploration de voisinages complémentaires
- Relocate: Inter-route
- Exchange: Inter-route bidirectionnel
- 2-opt: Intra-route qualité
- Convergence vers meilleurs optima locaux

### Pourquoi SA + Tabu?

**SA seul**:
- Bonne diversification
- Peut accepter mauvaises solutions trop souvent

**Tabu seul**:
- Bonne intensification
- Peut cycler sans diversification

**Hybride SA + Tabu**:
- Meilleur des deux mondes
- SA pour diversification
- Tabu pour intensification et éviter cycles
- Critère d'aspiration pour flexibilité

---

## 📚 Références

### Algorithmes
1. **Clarke-Wright Savings**: Clarke, G., & Wright, J. W. (1964)
2. **Simulated Annealing**: Kirkpatrick et al. (1983)
3. **Tabu Search**: Glover, F. (1986)
4. **VND**: Hansen & Mladenović (2001)

### Instances
- CVRPLIB: http://vrp.atd-lab.inf.puc-rio.br/index.php/en/

---

## ✅ Checklist Avant Soumission

- [ ] Algorithme simple fonctionne sur A-n32-k5
- [ ] Algorithme avancé fonctionne sur A-n32-k5
- [ ] Gap moyen < 7% sur 20 runs (A-n32-k5)
- [ ] Tests sur X-n101-k25 effectués
- [ ] Tests sur M-n200-k17 effectués (si temps)
- [ ] Toutes solutions sont faisables (capacité respectée)
- [ ] Documentation complétée
- [ ] Code commenté en français

---

## 🆘 Support

En cas de problème:
1. Vérifier que tous les fichiers .vrp sont accessibles
2. Vérifier version Python >= 3.8
3. Vérifier installation numpy
4. Consulter section Débogage ci-dessus

---

**Dernière mise à jour**: 10 Novembre 2025  
**Auteur**: Équipe VRP Project  
**Statut**: Prêt pour tests
