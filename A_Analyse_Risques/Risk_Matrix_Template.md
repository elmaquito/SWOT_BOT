# Matrice de Risques - Template
## Projet : Montée de version Apache 2.4.3 vers 2.4.6

---

## 📋 ÉTAPE 1 : Identification et Hiérarchisation des Risques

### Tableau des Risques Identifiés

| ID | Risque | Origine SWOT | Probabilité (P) | Impact (I) | Criticité (P×I) | Priorité |
|----|--------|--------------|-----------------|------------|-----------------|----------|
| R01 | Régression fonctionnelle en production | T1 | 3 | 5 | 15 | 🔴 Critique |
| R02 | Incompatibilité modules tiers | T2, W3 | 4 | 4 | 16 | 🔴 Critique |
| R03 | Indisponibilité prolongée du service | T3, W1 | 2 | 5 | 10 | 🟠 Élevé |
| R04 | Perte de données ou de configuration | W4 | 2 | 5 | 10 | 🟠 Élevé |
| R05 | Tests insuffisants avant migration | W5 | 3 | 4 | 12 | 🟠 Élevé |
| R06 | Ressources humaines indisponibles | W2 | 2 | 3 | 6 | 🟡 Moyen |
| R07 | Problèmes de performance post-migration | T5 | 2 | 3 | 6 | 🟡 Moyen |
| R08 | Retour arrière (rollback) nécessaire | T1 | 2 | 4 | 8 | 🟠 Élevé |
| R09 | Résistance au changement des équipes | T4 | 3 | 2 | 6 | 🟡 Moyen |
| R10 | Documentation post-migration incomplète | W4 | 3 | 2 | 6 | 🟡 Moyen |

### Échelles d'Évaluation

#### Probabilité (P)
- 1 = Très faible (< 10%)
- 2 = Faible (10-30%)
- 3 = Moyenne (30-50%)
- 4 = Élevée (50-70%)
- 5 = Très élevée (> 70%)

#### Impact (I)
- 1 = Négligeable
- 2 = Faible
- 3 = Moyen
- 4 = Important
- 5 = Critique

#### Criticité (P × I)
- 1-4 = 🟢 Faible
- 5-9 = 🟡 Moyen
- 10-14 = 🟠 Élevé
- 15-25 = 🔴 Critique

---

## 📊 ÉTAPE 2 : Matrice de Risques Visuelle

### Matrice Probabilité × Impact

```
         Impact →
         1    2    3    4    5
    5 │      │    R09  │         │         │         │
P   4 │      │         │         │    R02  │         │
r   3 │      │         │    R10  │    R05  │    R01  │
o   2 │      │    R06  │    R07  │    R08  │  R03,R04│
b   1 │      │         │         │         │         │
a
b
i
l
i
t
é
```

### Répartition par Niveau de Criticité

- 🔴 **Critique (15-25)** : 2 risques → R01, R02
- 🟠 **Élevé (10-14)** : 4 risques → R03, R04, R05, R08
- 🟡 **Moyen (5-9)** : 4 risques → R06, R07, R09, R10
- 🟢 **Faible (1-4)** : 0 risques

---

## 🎯 ÉTAPE 3 : Plan d'Action et Mesures de Mitigation

### Risques Critiques 🔴

#### R01 - Régression fonctionnelle en production
**Stratégie** : Réduction (Réduire la probabilité)

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Tests exhaustifs en environnement de pré-production<br>• Création de cas de tests couvrant tous les scénarios critiques<br>• Tests de non-régression automatisés |
| **Action corrective** | • Procédure de rollback documentée et testée<br>• Sauvegarde complète avant migration<br>• Équipe d'astreinte pendant 48h post-migration |
| **Responsable** | Chef de projet technique |
| **Délai** | J-15 avant migration |
| **Coût estimé** | 10 jours-homme |
| **Indicateur de suivi** | • Taux de couverture des tests > 90%<br>• Temps de rollback < 30 minutes |

#### R02 - Incompatibilité modules tiers
**Stratégie** : Réduction (Réduire la probabilité et l'impact)

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Inventaire complet des modules utilisés<br>• Vérification de compatibilité avec Apache 2.4.6<br>• Tests d'intégration de chaque module<br>• Mise à jour des modules avant la migration principale |
| **Action corrective** | • Liste des modules alternatifs identifiés<br>• Solutions de contournement documentées |
| **Responsable** | Architecte technique |
| **Délai** | J-20 avant migration |
| **Coût estimé** | 8 jours-homme |
| **Indicateur de suivi** | • 100% des modules testés et validés |

---

### Risques Élevés 🟠

#### R03 - Indisponibilité prolongée du service
**Stratégie** : Acceptation avec mitigation

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Planification de la fenêtre de maintenance (nuit/weekend)<br>• Communication aux utilisateurs 1 semaine à l'avance<br>• Répétition de la procédure en pré-production<br>• Checklist détaillée des étapes |
| **Action corrective** | • Plan de communication de crise<br>• Équipe de support renforcée |
| **Responsable** | Responsable production |
| **Délai** | J-7 avant migration |
| **Coût estimé** | 3 jours-homme |
| **Indicateur de suivi** | • Durée de maintenance réelle vs prévue |

#### R04 - Perte de données ou de configuration
**Stratégie** : Transfert (Sauvegarde et restauration)

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Sauvegarde complète du serveur (données + configuration)<br>• Sauvegarde externalisée<br>• Test de restauration<br>• Documentation de la configuration actuelle |
| **Action corrective** | • Procédure de restauration testée<br>• Sauvegarde vérifiée avant migration |
| **Responsable** | Administrateur système |
| **Délai** | J-1 avant migration |
| **Coût estimé** | 2 jours-homme |
| **Indicateur de suivi** | • Sauvegarde testée et validée |

#### R05 - Tests insuffisants avant migration
**Stratégie** : Réduction (Augmenter la couverture des tests)

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Plan de tests détaillé<br>• Tests fonctionnels, de charge et de sécurité<br>• Environnement de test iso-production<br>• Tests utilisateurs (UAT) |
| **Action corrective** | • Tests complémentaires si anomalie détectée<br>• Revue des résultats par comité technique |
| **Responsable** | Responsable qualité |
| **Délai** | J-10 avant migration |
| **Coût estimé** | 7 jours-homme |
| **Indicateur de suivi** | • Tous les tests au vert |

#### R08 - Retour arrière (rollback) nécessaire
**Stratégie** : Acceptation (Préparation au retour arrière)

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Procédure de rollback documentée et testée<br>• Point de restauration système<br>• Snapshot de la VM si applicable<br>• Critères de GO/NO-GO définis |
| **Action corrective** | • Exécution du rollback selon procédure<br>• Analyse post-mortem pour comprendre l'échec |
| **Responsable** | Chef de projet technique |
| **Délai** | J-5 avant migration |
| **Coût estimé** | 3 jours-homme |
| **Indicateur de suivi** | • Temps de rollback testé < 30 minutes |

---

### Risques Moyens 🟡

#### R06 - Ressources humaines indisponibles
**Stratégie** : Réduction

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Planification des disponibilités<br>• Formation/doublure des compétences critiques<br>• Documentation des procédures |
| **Responsable** | Chef de projet |
| **Délai** | J-30 |
| **Coût estimé** | 2 jours-homme |

#### R07 - Problèmes de performance post-migration
**Stratégie** : Surveillance

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Tests de charge avant migration<br>• Monitoring renforcé post-migration<br>• Baseline de performance établie |
| **Responsable** | Ingénieur performance |
| **Délai** | J-10 |
| **Coût estimé** | 3 jours-homme |

#### R09 - Résistance au changement des équipes
**Stratégie** : Communication

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Communication sur les bénéfices<br>• Formation des équipes<br>• Implication dans le processus |
| **Responsable** | Chef de projet |
| **Délai** | J-15 |
| **Coût estimé** | 2 jours-homme |

#### R10 - Documentation post-migration incomplète
**Stratégie** : Prévention

| Élément | Description |
|---------|-------------|
| **Action préventive** | • Template de documentation préparé<br>• Documentation au fil de l'eau<br>• Revue de documentation obligatoire |
| **Responsable** | Responsable documentation |
| **Délai** | J+5 |
| **Coût estimé** | 3 jours-homme |

---

## 📈 ÉTAPE 4 : Suivi des Risques

### Tableau de Bord de Suivi

| ID | Risque | Statut | Actions réalisées | % Avancement | Date MAJ |
|----|--------|--------|-------------------|--------------|----------|
| R01 | Régression fonctionnelle | 🟡 En cours | Tests en préparation | 40% | JJ/MM/AAAA |
| R02 | Incompatibilité modules | 🟡 En cours | Inventaire terminé | 30% | JJ/MM/AAAA |
| R03 | Indisponibilité service | 🔵 Planifié | Fenêtre validée | 80% | JJ/MM/AAAA |
| R04 | Perte de données | 🟡 En cours | Procédure en test | 50% | JJ/MM/AAAA |
| R05 | Tests insuffisants | 🔴 À démarrer | Plan en rédaction | 10% | JJ/MM/AAAA |
| ... | ... | ... | ... | ... | ... |

### Légende Statut
- 🔴 À démarrer
- 🟡 En cours
- 🟢 Terminé
- 🔵 Planifié

---

## 📝 Notes

- Cette matrice doit être mise à jour régulièrement (au minimum hebdomadairement)
- Chaque risque doit avoir un responsable identifié
- Les actions doivent être SMART (Spécifiques, Mesurables, Atteignables, Réalistes, Temporellement définies)
- Un comité de pilotage doit valider les actions sur les risques critiques

---

*Template à adapter selon votre contexte et les risques spécifiques identifiés dans votre analyse SWOT.*
