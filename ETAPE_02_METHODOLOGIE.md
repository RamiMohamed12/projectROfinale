# Étape 2 : Méthodologie de Résolution - VRPTW avec Makespan Minimization

**Date:** November 5, 2025  
**Statut:** À Valider ✓  
**Objectif:** Décrire l'algorithme hybride pour résoudre le VRP avec fenêtres temporelles

---

## 1. Vue d'ensemble de l'Algorithme

### 1.1 Architecture Générale

```
ALGORITHME HYBRIDE : Construction → Amélioration Locale → Métaheuristique
├─ PHASE 1 : Construction Greedy (Solution initiale)
├─ PHASE 2 : Local Search (Amélioration déterministe)
└─ PHASE 3 : Simulated Annealing + Tabu-Guided Intensification (Exploration stochastique)
```

### 1.2 Approche Globale

**Priorité 1 : Respect des Contraintes de Fenêtres Temporelles [8-17]**
- Les fenêtres temporelles sont des **contraintes dures** (hard constraints)
- Toute route violant [8-17] est **rejetée immédiatement**
- Pas d'attente autorisée

**Priorité 2 : Minimisation de Distance**
- Secondaire mais important pour coûts opérationnels
- Utilisé comme critère de rupture (tiebreaker) du makespan

**Priorité 3 : Makespan (Heure de Retour du Dernier Camion)**
- Objectif principal : quand le dernier véhicule revient-il?
- Minimisé naturellement via l'équilibre de charge

---

## 2. PHASE 1 : Construction Greedy

### 2.1 Algorithme de Construction

**Objectif :** Créer une solution initiale **réalisable** (respectant fenêtres temporelles)

**Pseudocode :**

```
FONCTION ConstructionGreedy(instance):
    routes ← []                        # Liste de routes (une par véhicule)
    clients_non_visités ← {1, 2, ..., n}
    
    TANT QUE clients_non_visités ≠ ∅:
        route ← [0]                    # Nouvelle route commençant au dépôt
        temps_courant ← 480            # 8:00 AM en minutes
        capacité_restante ← ∞           # Capacité ignorée
        
        TANT QUE clients_non_visités ≠ ∅:
            # Sélectionner le meilleur client à ajouter
            meilleur_client ← NULL
            meilleur_score ← ∞
            
            POUR CHAQUE client c ∈ clients_non_visités:
                # Essayer d'ajouter c à la route
                temps_arrivée ← temps_courant + distance(route[-1], c)
                
                # Vérifier fenêtre temporelle [8, 17]
                SI temps_arrivée > 1020 (17:00):
                    CONTINUER  # Client non accessible aujourd'hui
                
                SI temps_arrivée < 480 (8:00):
                    CONTINUER  # Trop tôt, pas d'attente autorisée
                
                # Vérifier si route peut revenir au dépôt
                temps_retour ← temps_arrivée + distance(c, 0)
                SI temps_retour > 1020:
                    CONTINUER  # Retour après 17:00, infaisable
                
                # Calculer le score (combiner distance + temps)
                distance_détour ← distance(route[-1], c) + distance(c, 0)
                                 - distance(route[-1], 0)
                score ← distance_détour  # Priorité: distance
                
                SI score < meilleur_score:
                    meilleur_score ← score
                    meilleur_client ← c
            
            SI meilleur_client = NULL:
                SORTIR  # Pas d'autres clients réalisables pour cette route
            
            # Ajouter le meilleur client à la route
            route.ajouter(meilleur_client)
            clients_non_visités.retirer(meilleur_client)
            temps_courant ← temps_arrivée
        
        route.ajouter(0)  # Retour au dépôt
        routes.ajouter(route)
    
    RETOURNER routes

FIN FONCTION
```

### 2.2 Sélection du Client (Priorités)

**Critère Principal : Faisabilité des Fenêtres Temporelles**

Pour chaque client $c$ non visité :

1. **Vérifier accessibilité :**
   - Temps d'arrivée à $c$ : $\text{arrival}_c = \text{temps\_courant} + t_{c-1,c}$
   - Doit respecter : $480 \leq \text{arrival}_c \leq 1020$ (8h-17h)
   - **PAS d'attente** : si $\text{arrival}_c < 480$, rejeté

2. **Vérifier retour au dépôt :**
   - Temps de retour : $\text{return}_k = \text{arrival}_c + t_{c,0}$
   - Doit respecter : $\text{return}_k \leq 1020$ (retour avant 17h)

3. **Calculer score de distance :**
   $$\text{score}_c = \text{distance}(i, c) + \text{distance}(c, 0) - \text{distance}(i, 0)$$
   
   Où $i$ est le dernier client de la route actuelle

4. **Sélectionner :** Client avec score minimal (détour minimal)

### 2.3 Propriétés de la Solution Initiale

- ✅ **Réalisabilité garantie** : Toutes les routes respectent [8-17]
- ✅ **Coût raisonnable** : Heuristique nearest-neighbor approuvée
- ✅ **Tous les clients servis** : Chaque client visite

---

## 3. PHASE 2 : Local Search (Amélioration Déterministe)

### 3.1 Stratégie : Relocate Uniquement

**Définition :** Relocate = prendre un client d'une route et l'insérer ailleurs

**Pseudocode :**

```
FONCTION LocalSearch(routes):
    amélioration_trouvée ← VRAI
    
    TANT QUE amélioration_trouvée:
        amélioration_trouvée ← FAUX
        
        POUR CHAQUE route_source ∈ routes:
            POUR CHAQUE position_client ∈ route_source (sauf dépôt):
                client ← route_source[position_client]
                
                # Essayer de relocaliser dans chaque route cible
                POUR CHAQUE route_cible ∈ routes:
                    POUR CHAQUE position_insertion ∈ route_cible:
                        # Créer nouvelle solution candidate
                        routes_candidate ← routes copie
                        routes_candidate[source].supprimer(client)
                        routes_candidate[cible].insérer_à(position_insertion, client)
                        
                        # Vérifier faisabilité
                        SI est_faisable(routes_candidate):
                            coût_nouveau ← calculer_coût(routes_candidate)
                            coût_ancien ← calculer_coût(routes)
                            
                            SI coût_nouveau < coût_ancien:
                                routes ← routes_candidate
                                amélioration_trouvée ← VRAI
                                SORTIR (et recommencer)

RETOURNER routes

FIN FONCTION
```

### 3.2 Vérification de Faisabilité après Relocate

Après chaque relocalisation, vérifier :

```
FONCTION est_faisable(routes):
    POUR CHAQUE route ∈ routes:
        temps_courant ← 480  # Départ à 8h
        
        POUR CHAQUE client ∈ route (sauf dépôt):
            temps_arrivée ← temps_courant + distance(client_précédent, client)
            
            # Contraintes dures
            SI temps_arrivée < 480 OU temps_arrivée > 1020:
                RETOURNER FAUX  # Fenêtre temporelle violée
            
            temps_courant ← temps_arrivée
        
        # Vérifier retour au dépôt
        temps_retour ← temps_courant + distance(dernier_client, dépôt)
        SI temps_retour > 1020:
            RETOURNER FAUX  # Retour après 17h
    
    RETOURNER VRAI

FIN FONCTION
```

### 3.3 Fonction de Coût

**Coût lexicographique (priorité) :**

$$\text{Coût}(\text{routes}) = (T_{\max}, \text{distance\_totale})$$

Où :
- $T_{\max} = \max_k (\text{temps\_retour}_k)$ = makespan
- $\text{distance\_totale} = \sum_k \sum_i \sum_j c_{ij} x_{ijk}$

**Comparaison :**
```
SI T_max_nouveau < T_max_ancien:
    Nouvelle solution est MEILLEURE
SINON SI T_max_nouveau = T_max_ancien:
    SI distance_nouvelle < distance_ancienne:
        Nouvelle solution est MEILLEURE
```

---

## 4. PHASE 3 : Simulated Annealing + Tabu-Guided Intensification

### 4.1 Cadre Général du SA

```
FONCTION SimulatedAnnealing(routes_initiales, temps_limite):
    routes_actuelles ← routes_initiales
    routes_meilleures ← routes_initiales
    
    # Initialiser la température
    T_0 ← initialiser_température(routes_initiales)
    T ← T_0
    
    # Paramètres SA
    alpha ← 0.95           # Taux de refroidissement
    iterations_par_T ← 100 # Itérations à chaque niveau de température
    T_min ← 0.01           # Seuil de température minimale
    
    temps_debut ← now()
    
    TANT QUE (T > T_min) ET (now() - temps_debut < temps_limite):
        
        # Phase normale SA (iterations_par_T itérations)
        POUR iteration = 1 À iterations_par_T:
            routes_candidate ← générer_voisin(routes_actuelles)
            
            SI est_faisable(routes_candidate):
                delta_coût ← calculer_delta_coût(routes_candidate, routes_actuelles)
                
                # Critère d'acceptation Metropolis
                SI delta_coût < 0 OU random() < exp(-delta_coût / T):
                    routes_actuelles ← routes_candidate
                    
                    # Mettre à jour meilleure solution
                    SI est_meilleur(routes_candidate, routes_meilleures):
                        routes_meilleures ← routes_candidate
        
        # Tabu-Guided Intensification : Si pas d'amélioration
        SI est_meilleur(routes_actuelles, routes_meilleures) = FAUX:
            routes_actuelles ← appliquer_intensification_tabu(routes_meilleures)
        
        # Refroidissement géométrique
        T ← alpha * T
    
    RETOURNER routes_meilleures

FIN FONCTION
```

### 4.2 Initialisation de la Température

**Méthode :** Basée sur la variabilité de la solution initiale

```
FONCTION initialiser_température(routes):
    # Générer plusieurs solutions voisines
    delta_coûts ← []
    POUR i = 1 À 100:
        routes_voisin ← générer_voisin(routes)
        delta ← calculer_delta_coût(routes_voisin, routes)
        delta_coûts.ajouter(abs(delta))
    
    # T_0 telle que P(acceptation initiale) ≈ 0.8
    delta_moyen ← moyenne(delta_coûts)
    T_0 ← -delta_moyen / ln(0.8)  ≈ 4 * delta_moyen
    
    RETOURNER T_0

FIN FONCTION
```

### 4.3 Génération de Voisin

**Stratégie :** Appliquer un mouvement Relocate aléatoire

```
FONCTION générer_voisin(routes):
    routes_voisin ← routes copie
    
    # Sélectionner aléatoirement une route source
    route_source_idx ← random(0, len(routes) - 1)
    route_source ← routes_voisin[route_source_idx]
    
    SI len(route_source) ≤ 2:  # Seulement dépôt
        RETOURNER routes_voisin  # Pas de client à relocaliser
    
    # Sélectionner aléatoirement un client (pas le dépôt)
    client_idx ← random(1, len(route_source) - 2)
    client ← route_source[client_idx]
    
    # Sélectionner aléatoirement une route cible
    route_cible_idx ← random(0, len(routes) - 1)
    route_cible ← routes_voisin[route_cible_idx]
    
    # Sélectionner position aléatoire d'insertion
    position_insertion ← random(1, len(route_cible))
    
    # Appliquer le mouvement
    routes_voisin[route_source_idx].supprimer(client_idx)
    routes_voisin[route_cible_idx].insérer_à(position_insertion, client)
    
    RETOURNER routes_voisin

FIN FONCTION
```

### 4.4 Tabu-Guided Intensification

**Stratégie :** Quand SA stagne, intensifier autour de la meilleure solution

```
FONCTION appliquer_intensification_tabu(routes_meilleures):
    liste_tabu ← ensemble vide
    routes_actuelles ← routes_meilleures
    
    # Effectuer 500 itérations Tabu Search
    POUR iteration = 1 À 500:
        meilleur_voisin ← NULL
        meilleur_delta ← +∞
        
        # Explorer tous les mouvements (sauf tabu)
        POUR CHAQUE client ∈ tous_les_clients:
            POUR CHAQUE position_cible ∈ toutes_les_positions:
                mouvement ← (client, position_cible)
                
                SI mouvement ∉ liste_tabu:
                    routes_voisin ← appliquer_mouvement(routes_actuelles, mouvement)
                    
                    SI est_faisable(routes_voisin):
                        delta ← calculer_delta_coût(routes_voisin, routes_actuelles)
                        
                        SI delta < meilleur_delta:
                            meilleur_delta ← delta
                            meilleur_voisin ← routes_voisin
        
        # Accepter meilleur voisin
        routes_actuelles ← meilleur_voisin
        liste_tabu.ajouter(mouvement)
        
        # Garder tabu actif pour 10 itérations
        SI len(liste_tabu) > 50:
            liste_tabu.supprimer(élément_le_plus_ancien)
    
    RETOURNER routes_actuelles

FIN FONCTION
```

### 4.5 Critère d'Arrêt

L'algorithme s'arrête quand **PREMIER** des critères est satisfait :

1. **Température trop basse :** $T < T_{\min}$ (ex: 0.01)
2. **Limite de temps atteinte :** $\text{temps\_écoulé} > \text{temps\_limite}$ (ex: 300s)

---

## 5. Fluxogramme Global

```
DÉBUT
  │
  ├─→ PHASE 1 : Construction Greedy
  │   └─→ Solution initiale réalisable
  │
  ├─→ PHASE 2 : Local Search (Relocate)
  │   └─→ Solution localement optimale
  │
  ├─→ PHASE 3 : Simulated Annealing
  │   ├─→ Itérations SA avec refroidissement géométrique
  │   ├─→ Intensification Tabu si stagnation
  │   └─→ Meilleure solution trouvée
  │
  └─→ FIN
     Retourner : routes optimales, makespan, distance
```

---

## 6. Implémentation : Détails Techniques

### 6.1 Structure de Données

**Classe Route :**
```python
class Route:
    def __init__(self, depot_node):
        self.nodes = [depot_node]  # [0, client1, client2, ..., 0]
        self.times = [480]          # Heure d'arrivée à chaque nœud
        self.distance = 0.0         # Distance totale
        self.makespan = 480         # Heure de retour au dépôt
```

**Classe VRPSolution :**
```python
class VRPSolution:
    def __init__(self):
        self.routes = []            # Liste de Route
        self.total_distance = 0.0
        self.makespan = 0.0
        self.cost = (makespan, distance)  # Tuple pour comparaison
```

### 6.2 Paramètres Configurables

| Paramètre | Valeur | Description |
|-----------|--------|-------------|
| `T_0` | Adaptive | Température initiale (calculée) |
| `alpha` | 0.95 | Taux de refroidissement |
| `iterations_par_T` | 100 | Itérations par niveau T |
| `T_min` | 0.01 | Seuil d'arrêt température |
| `temps_limite` | 300s | Limite temps SA |
| `tabu_iterations` | 500 | Itérations phase Tabu |
| `tabu_tenure` | 10 | Durée d'un mouvement en Tabu |

### 6.3 Pseudocode Principal

```
FONCTION Résoudre(instance, temps_limite):
    # Phase 1
    routes ← ConstructionGreedy(instance)
    meilleure_solution ← routes
    
    # Phase 2
    routes ← LocalSearch(routes)
    SI meilleure_solution > routes:
        meilleure_solution ← routes
    
    # Phase 3
    routes ← SimulatedAnnealing(routes, temps_limite)
    
    RETOURNER routes

FIN FONCTION
```

---

## 7. Gestion des Fenêtres Temporelles

### 7.1 Règles Strictes (Hard Constraints)

Toute route violant ces règles est **rejetée** :

```
Règle 1 : Pas d'arrivée avant 8:00 AM (480 min)
Règle 2 : Pas d'arrivée après 17:00 PM (1020 min)
Règle 3 : Pas d'attente autorisée
Règle 4 : Retour au dépôt avant 17:00 PM
```

### 7.2 Vérification

```python
def est_faisable(route, instance):
    temps_courant = 480  # Départ 8h
    
    for i, node in enumerate(route[:-1]):  # Sauf dernier nœud (retour)
        next_node = route[i + 1]
        temps_arrivée = temps_courant + instance.distance[node][next_node]
        
        # Vérifier fenêtre temporelle
        if temps_arrivée < 480 or temps_arrivée > 1020:
            return False
        
        temps_courant = temps_arrivée
    
    # Vérifier retour au dépôt
    temps_retour = temps_courant + instance.distance[route[-2]][0]
    if temps_retour > 1020:
        return False
    
    return True
```

---

## 8. Métriques d'Évaluation

### 8.1 Objectif Principal

**Makespan minimisé :**
$$T_{\max} = \max_k (\text{temps\_retour}_k)$$

Puis **Distance** comme tiebreaker.

### 8.2 Métriques Secondaires

- **Distance totale :** $\sum_k \sum_i \sum_j c_{ij} x_{ijk}$
- **Nombre de véhicules utilisés :** $|K|$
- **Temps d'exécution :** Secondes
- **Gap vs optimal :** $(T_{\max}^{\text{mien}} - T_{\max}^{\text{optimal}}) / T_{\max}^{\text{optimal}} \times 100\%$

---

## 9. Résumé de la Méthodologie

### Étapes Clés

✅ **Phase 1 (Greedy)** :
- Construire solution initiale réalisable
- Priorité : fenêtres temporelles [8-17]
- Sélection : nearest-neighbor + vérification faisabilité

✅ **Phase 2 (Local Search)** :
- Amélioration déterministe avec Relocate
- Critère d'arrêt : aucune amélioration trouvée
- Rejeter routes infaisables

✅ **Phase 3 (SA + Tabu)** :
- Exploration stochastique avec refroidissement géométrique
- Intensification Tabu lors de stagnation
- Arrêt : $T < T_{\min}$ ou temps atteint

### Propriétés

- **Robustesse** : Toujours retourner solution réalisable
- **Qualité** : Amélioration progressive garantie
- **Scalabilité** : Temps paramétrable, adapté aux grandes instances
- **Équité** : Équilibre charge entre véhicules via makespan

---

## 10. Points de Validation

**À valider avant implémentation :**

- ✓ Phase 1 : Construction Greedy acceptée?
- ✓ Phase 2 : Local Search (Relocate uniquement) OK?
- ✓ Phase 3 : SA + Tabu avec paramètres spécifiés OK?
- ✓ Gestion fenêtres : Rejet hard constraints OK?
- ✓ Makespan : Implémentation simple acceptée?
- ✓ Métriques : Coût lexicographique clair?

**À confirmer avant de coder :**

- Temps limite recommandé pour SA? (300s par défaut?)
- Nombre d'itérations par température? (100 par défaut?)
- Température initiale : adaptive OK?

---

**Document prêt pour validation ✓**

**À valider par l'utilisateur avant implémentation Étape 3.**
