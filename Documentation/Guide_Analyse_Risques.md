# Guide - Analyse de Risques (Partie A)

## 🎯 Objectif

L'analyse de risques permet d'identifier, d'évaluer et de planifier les actions pour gérer les risques d'un projet. Cette partie comprend 3 livrables principaux dans un fichier Excel unique.

---

## 📋 Structure du Livrable Excel

Votre fichier `NOM_Prenom_Analyse_Risques.xlsx` doit contenir **3 feuilles** :

### Feuille 1️⃣ : Analyse SWOT
### Feuille 2️⃣ : Hiérarchisation des Risques
### Feuille 3️⃣ : Matrice de Risques et Actions

---

## 1️⃣ FEUILLE 1 : ANALYSE SWOT

### Qu'est-ce que le SWOT ?

SWOT = **S**trengths, **W**eaknesses, **O**pportunities, **T**hreats
- **Forces (Strengths)** : Atouts internes du projet
- **Faiblesses (Weaknesses)** : Points faibles internes
- **Opportunités (Opportunities)** : Facteurs externes favorables
- **Menaces (Threats)** : Facteurs externes défavorables

### Structure Recommandée dans Excel

```
┌─────────────────────────────────────────────────────────────┐
│                    ANALYSE SWOT                              │
│           Montée de version Apache 2.4.3 → 2.4.6            │
└─────────────────────────────────────────────────────────────┘

╔═══════════════════════════╦═══════════════════════════════╗
║    FORCES (Strengths)     ║   FAIBLESSES (Weaknesses)     ║
╠═══════════════════════════╬═══════════════════════════════╣
║ • S1: [Description]       ║ • W1: [Description]           ║
║ • S2: [Description]       ║ • W2: [Description]           ║
║ • S3: [Description]       ║ • W3: [Description]           ║
║ • ...                     ║ • ...                         ║
╚═══════════════════════════╩═══════════════════════════════╝

╔═══════════════════════════╦═══════════════════════════════╗
║ OPPORTUNITÉS (Opportunities)║    MENACES (Threats)        ║
╠═══════════════════════════╬═══════════════════════════════╣
║ • O1: [Description]       ║ • T1: [Description]           ║
║ • O2: [Description]       ║ • T2: [Description]           ║
║ • O3: [Description]       ║ • T3: [Description]           ║
║ • ...                     ║ • ...                         ║
╚═══════════════════════════╩═══════════════════════════════╝
```

### Conseils

1. **Nombre d'éléments** : 5-7 éléments par quadrant (minimum 4)
2. **Soyez spécifique** : Évitez les généralités
3. **Contextualisez** : Adaptez au projet Apache (pas de SWOT générique)
4. **Priorisez** : Mettez les éléments les plus importants en premier

### Exemple de Forces pour le projet Apache

✅ **BON** : "Amélioration de la sécurité - Apache 2.4.6 corrige 12 CVE critiques présentes dans 2.4.3"

❌ **À ÉVITER** : "Bonne sécurité"

---

## 2️⃣ FEUILLE 2 : HIÉRARCHISATION DES RISQUES

### Objectif

Identifier tous les risques du projet et les classer par ordre de priorité selon leur **Probabilité** et leur **Impact**.

### Structure du Tableau Excel

| ID | Risque | Origine SWOT | Probabilité (P) | Impact (I) | Criticité (P×I) | Priorité |
|----|--------|--------------|-----------------|------------|-----------------|----------|
| R01 | [Description du risque] | T1 | 3 | 5 | 15 | 🔴 Critique |
| R02 | [...] | W3, T2 | 4 | 4 | 16 | 🔴 Critique |
| ... | ... | ... | ... | ... | ... | ... |

### Échelles d'Évaluation

#### Probabilité (P) - de 1 à 5
| Valeur | Niveau | Définition | Pourcentage |
|--------|--------|------------|-------------|
| 1 | Très faible | Peu probable | < 10% |
| 2 | Faible | Possible mais peu courant | 10-30% |
| 3 | Moyenne | Probable | 30-50% |
| 4 | Élevée | Très probable | 50-70% |
| 5 | Très élevée | Quasi certain | > 70% |

#### Impact (I) - de 1 à 5
| Valeur | Niveau | Définition | Impact |
|--------|--------|------------|--------|
| 1 | Négligeable | Impact minimal | Aucune conséquence majeure |
| 2 | Faible | Impact mineur | Retard < 1 jour, coût < 500€ |
| 3 | Moyen | Impact modéré | Retard 1-3 jours, coût 500-2000€ |
| 4 | Important | Impact significatif | Retard > 3 jours, coût > 2000€ |
| 5 | Critique | Impact majeur | Échec possible du projet |

#### Criticité (P × I)
| Score | Niveau | Couleur | Action |
|-------|--------|---------|--------|
| 1-4 | Faible | 🟢 Vert | Surveillance |
| 5-9 | Moyen | 🟡 Jaune | Suivi régulier |
| 10-14 | Élevé | 🟠 Orange | Plan d'action obligatoire |
| 15-25 | Critique | 🔴 Rouge | Action immédiate |

### Conseils

1. **Minimum 10 risques** identifiés
2. **Lien avec SWOT** : Chaque risque doit être lié à un élément SWOT
3. **Description précise** : Le risque doit être compréhensible sans contexte additionnel
4. **Calcul automatique** : Utilisez une formule Excel pour P×I

**Formule Excel pour Criticité** :
```
=D2*E2
```

**Formule Excel pour Priorité** :
```
=SI(F2>=15;"🔴 Critique";SI(F2>=10;"🟠 Élevé";SI(F2>=5;"🟡 Moyen";"🟢 Faible")))
```

### Exemple de Risques

| ID | Risque | Origine | P | I | Criticité | Priorité |
|----|--------|---------|---|---|-----------|----------|
| R01 | Régression fonctionnelle en production après migration | T1 | 3 | 5 | 15 | 🔴 Critique |
| R02 | Incompatibilité de modules tiers avec Apache 2.4.6 | T2, W3 | 4 | 4 | 16 | 🔴 Critique |
| R03 | Indisponibilité du service pendant plus de 4h | T3, W1 | 2 | 5 | 10 | 🟠 Élevé |

---

## 3️⃣ FEUILLE 3 : MATRICE DE RISQUES ET ACTIONS

### Partie A : Matrice Visuelle

Créez une **matrice visuelle** Probabilité × Impact avec les risques positionnés.

#### Exemple de Structure

```
       Impact →
       1    2    3    4    5
    5 │    │    │ R09│    │    │
P   4 │    │    │    │R02 │    │
r   3 │    │    │R10 │R05 │R01 │
o   2 │    │R06 │R07 │R08 │R03 │
b   1 │    │    │    │    │R04 │
a
b
i
l
i
t
é
```

**Dans Excel** : 
- Créez un tableau 5×5
- Placez les ID des risques dans les cellules appropriées
- Utilisez des couleurs (vert/jaune/orange/rouge) pour les zones

### Partie B : Plan d'Action Détaillé

Pour chaque risque **critique et élevé**, créez un plan d'action détaillé.

#### Structure du Plan d'Action

| Élément | Description |
|---------|-------------|
| **ID Risque** | R01 |
| **Risque** | Régression fonctionnelle en production |
| **Criticité** | 15 (Critique) |
| **Stratégie** | Réduction / Évitement / Transfert / Acceptation |
| **Actions Préventives** | • Action 1<br>• Action 2<br>• Action 3 |
| **Actions Correctives** | • Action 1 (si le risque se réalise)<br>• Action 2 |
| **Responsable** | [Nom du responsable] |
| **Délai** | J-15 avant migration |
| **Coût estimé** | 10 jours-homme / X k€ |
| **Indicateurs de suivi** | • KPI 1<br>• KPI 2 |

### Les 4 Stratégies de Gestion des Risques

1. **ÉVITEMENT** : Modifier le plan pour éliminer le risque
   - Exemple : Changer de version cible si 2.4.6 pose trop de problèmes

2. **RÉDUCTION** : Réduire la probabilité ou l'impact
   - Exemple : Tests exhaustifs pour réduire le risque de régression

3. **TRANSFERT** : Transférer le risque à un tiers
   - Exemple : Souscrire une assurance, externaliser à un expert

4. **ACCEPTATION** : Accepter le risque et prévoir un plan B
   - Exemple : Accepter une courte indisponibilité, prévoir un rollback

### Conseils

1. **Priorisation** : Traitez d'abord les risques critiques et élevés
2. **Actions SMART** : Spécifiques, Mesurables, Atteignables, Réalistes, Temporellement définies
3. **Responsable identifié** : Chaque action doit avoir un responsable nommé
4. **Indicateurs** : Définissez comment vous mesurerez l'efficacité des actions
5. **Coûts** : Estimez les ressources nécessaires (jours-homme, budget)

### Exemple Complet

---

**🔴 RISQUE R01 - CRITIQUE (Criticité: 15)**

**Risque** : Régression fonctionnelle en production après migration

**Stratégie** : Réduction (Réduire la probabilité)

**Actions Préventives** :
1. Créer une suite de tests de non-régression complète couvrant 100% des fonctionnalités critiques
2. Effectuer une répétition générale en environnement de pré-production
3. Mettre en place un environnement de test iso-production
4. Impliquer les équipes métier dans la validation (UAT)

**Actions Correctives** (si le risque se réalise) :
1. Exécuter la procédure de rollback (retour à Apache 2.4.3)
2. Analyser la cause racine de la régression
3. Corriger le problème et re-tester
4. Communiquer aux parties prenantes

**Responsable** : Chef de projet technique + Responsable Qualité

**Délai** : Actions préventives à réaliser à J-15 avant migration

**Coût estimé** : 10 jours-homme (environ 6 000 €)

**Indicateurs de suivi** :
- Taux de couverture des tests : objectif 95%
- Nombre de régressions détectées en pré-production : objectif 0
- Temps de rollback testé : objectif < 30 minutes

**Statut** : 🟡 En cours

---

## 📊 Présentation et Mise en Forme Excel

### Conseils de Mise en Forme

1. **Utilisez des couleurs** :
   - 🔴 Rouge pour critique
   - 🟠 Orange pour élevé
   - 🟡 Jaune pour moyen
   - 🟢 Vert pour faible

2. **Tableaux structurés** :
   - Utilisez les bordures pour séparer les sections
   - Mettez les en-têtes en gras
   - Utilisez le centrage pour les valeurs numériques

3. **Mise en forme conditionnelle** :
   - Appliquez des couleurs automatiques selon la criticité
   - Exemple : Si Criticité >= 15, cellule rouge

4. **Graphiques** :
   - Ajoutez un graphique de répartition des risques par niveau
   - Ajoutez un graphique d'évolution (si suivi dans le temps)

### Exemple de Mise en Forme Conditionnelle Excel

Pour colorier automatiquement la colonne "Priorité" :

1. Sélectionnez la plage de la colonne Priorité
2. Accueil > Mise en forme conditionnelle > Nouvelle règle
3. Règle basée sur une formule :
   - Si Criticité >= 15 : Rouge (RGB: 255, 200, 200)
   - Si Criticité >= 10 : Orange (RGB: 255, 230, 200)
   - Si Criticité >= 5 : Jaune (RGB: 255, 255, 200)
   - Sinon : Vert (RGB: 200, 255, 200)

---

## ✅ Checklist Avant Remise

### Feuille 1 : SWOT
- [ ] 4-7 Forces identifiées et décrites
- [ ] 4-7 Faiblesses identifiées et décrites
- [ ] 4-7 Opportunités identifiées et décrites
- [ ] 4-7 Menaces identifiées et décrites
- [ ] Tous les éléments sont spécifiques au projet Apache
- [ ] Mise en forme claire (tableaux, couleurs)

### Feuille 2 : Hiérarchisation
- [ ] Au moins 10 risques identifiés
- [ ] Chaque risque est lié à un élément SWOT (colonne "Origine")
- [ ] Probabilité et Impact évalués pour tous les risques
- [ ] Criticité calculée (formule P×I)
- [ ] Priorité attribuée selon le barème
- [ ] Risques triés par criticité décroissante

### Feuille 3 : Matrice et Actions
- [ ] Matrice visuelle 5×5 créée avec positionnement des risques
- [ ] Zones de la matrice colorées (vert/jaune/orange/rouge)
- [ ] Plan d'action détaillé pour tous les risques critiques (≥15)
- [ ] Plan d'action détaillé pour tous les risques élevés (10-14)
- [ ] Chaque action a un responsable, un délai, un coût
- [ ] Stratégie de gestion définie (Évitement/Réduction/Transfert/Acceptation)
- [ ] Indicateurs de suivi définis

### Général
- [ ] Nom du fichier : `NOM_Prenom_Analyse_Risques.xlsx`
- [ ] Nom et prénom indiqués dans le fichier
- [ ] Date du document
- [ ] Orthographe et grammaire vérifiées
- [ ] Mise en page soignée et professionnelle

---

## 💡 Astuces pour Réussir

1. **Soyez réaliste** : Basez-vous sur votre expérience et vos recherches
2. **Soyez exhaustif** : N'oubliez pas les risques techniques, humains, organisationnels
3. **Soyez cohérent** : Assurez la cohérence entre SWOT et risques
4. **Soyez actionnable** : Chaque action doit être concrète et réalisable
5. **Soyez visuel** : Utilisez couleurs, graphiques, mise en forme

---

## 📚 Ressources Utiles

- **Normes** : ISO 31000 (Management du risque)
- **Référentiels** : PMBOK Guide (PMI) - Chapitre Risk Management
- **Outils** : Excel, Matrice de risques, Analyse SWOT

---

**Bon travail ! 🚀**
