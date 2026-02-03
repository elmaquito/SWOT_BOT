# Guide - Plan d'Assurance Qualité (PAQ) - Partie B

## 🎯 Objectif

Le Plan d'Assurance Qualité (PAQ) est un document de référence qui définit comment la qualité sera gérée tout au long du projet. Il structure l'organisation, les processus et les responsabilités pour garantir le succès du projet.

---

## 📋 Structure du Livrable

Votre fichier `NOM_Prenom_PAQ.docx` ou `.pptx` doit suivre la structure du PAQ.

Vous avez 2 options de format :

### Option 1 : Document Word (RECOMMANDÉ)
- Format professionnel et complet
- Facile à structurer et à lire
- Permet des détails et des tableaux complexes
- **20-30 pages recommandées**

### Option 2 : Présentation PowerPoint
- Format synthétique et visuel
- Bon pour présenter à un COPIL
- Nécessite d'aller à l'essentiel
- **15-20 slides recommandées**

---

## 📑 Plan Détaillé du PAQ

### TABLE DES MATIÈRES COMPLÈTE

```
1. PRÉSENTATION DU PROJET
   1.1 Contexte
   1.2 Périmètre
   1.3 Objectifs
   1.4 Acteurs du Projet
   1.5 Planning
   1.6 Budget

2. ORGANISATION DU PROJET
   2.1 Structure de Gouvernance
   2.2 Moyens et Ressources
   2.3 Communication

3. MANAGEMENT DE LA QUALITÉ
   3.1 Politique Qualité
   3.2 Processus Qualité
   3.3 Indicateurs Qualité (KPI)

4. GESTION DE LA DOCUMENTATION
   4.1 Documents du Projet
   4.2 Gestion Documentaire

5. GESTION DE LA CONFIGURATION
   5.1 Périmètre de la Configuration
   5.2 Gestion des Environnements
   5.3 Gestion des Changements
   5.4 Gestion des Sauvegardes

6. GESTION DES TESTS
   6.1 Stratégie de Tests
   6.2 Plan de Tests Détaillé
   6.3 Critères d'Acceptation
   6.4 Gestion des Résultats

7. GESTION DES ANOMALIES
   7.1 Processus de Gestion
   7.2 Classification
   7.3 Suivi
   7.4 Critères de Blocage

8. GESTION DES RISQUES
   8.1 Processus
   8.2 Référence (Partie A)
   8.3 Suivi

9. CRITÈRES D'ACCEPTATION
   9.1 Critères Techniques
   9.2 Critères Projet
   9.3 Critères Métier
   9.4 Grille d'Acceptation

10. SUIVI ET CONTRÔLE
    10.1 Tableaux de Bord
    10.2 Reporting
    10.3 Réunions
    10.4 Alertes et Escalade

ANNEXES
```

---

## 📝 Guide Section par Section

### 1. PRÉSENTATION DU PROJET

#### 1.1 Contexte

**Quoi inclure** :
- Contexte général de l'entreprise
- Historique du projet
- Justification de la migration Apache
- Enjeux stratégiques

**Exemple** :
```
L'entreprise XYZ utilise Apache 2.4.3 depuis 2012 pour héberger 
5 applications web critiques. Un audit de sécurité réalisé en 
janvier 2026 a révélé 12 vulnérabilités CVE critiques nécessitant 
une mise à jour urgente vers la version 2.4.6.
```

#### 1.2 Périmètre

**Quoi inclure** :
- Périmètre fonctionnel (Inclus / Exclus)
- Périmètre technique (serveurs, OS, applications)
- Périmètre géographique (sites concernés)

**Astuce** : Utilisez des listes à puces ✅ / ❌

**Exemple** :
```
INCLUS :
✅ Migration Apache 2.4.3 → 2.4.6
✅ Mise à jour des modules
✅ Tests de validation
✅ Documentation

EXCLUS :
❌ Migration des applications
❌ Changement d'infrastructure réseau
❌ Optimisation applicative
```

#### 1.3 Objectifs

**Types d'objectifs** :
1. **Objectifs stratégiques** (vision long terme)
2. **Objectifs opérationnels** (actions concrètes)
3. **Objectifs qualité** (SMART)

**Critères SMART** :
- **S**pécifique
- **M**esurable
- **A**tteignable
- **R**éaliste
- **T**emporellement défini

**Exemple d'objectif SMART** :
```
❌ Mauvais : "Améliorer la sécurité"
✅ Bon : "Éliminer 100% des 12 CVE critiques d'ici la fin du projet (S10)"
```

**Tableau des Objectifs** :
| Objectif | Indicateur | Cible | Échéance |
|----------|-----------|-------|----------|
| Sécurité | Nb CVE critiques | 0 | J-Jour |
| Performance | Temps réponse | ≤ 150ms | J+7 |
| Disponibilité | Taux uptime | ≥ 99.9% | J+30 |

#### 1.4 Acteurs du Projet

**Qui inclure** :
1. **Comité de Pilotage (COPIL)** : Décideurs stratégiques
2. **Équipe Projet** : Ceux qui font le travail
3. **Parties Prenantes** : Ceux qui sont impactés

**Informations à fournir** :
- Nom (ou [Nom] si fictif)
- Rôle
- Responsabilités
- Disponibilité (% temps)

**Matrice RACI** :
- **R** = Responsible (Réalisateur)
- **A** = Accountable (Approbateur, décideur final)
- **C** = Consulted (Consulté)
- **I** = Informed (Informé)

**Exemple de Matrice RACI** :

| Activité | Chef Projet | Architecte | Ing. Sys | COPIL |
|----------|-------------|------------|----------|-------|
| Planification | A | C | C | R |
| Conception | C | R/A | C | I |
| Migration | A | C | R | I |
| Validation | C | C | C | R/A |

#### 1.5 Planning

**3 niveaux de planning** :

1. **Macro-Planning (Phases)** :
   - Phase 1 : Initialisation (S1-S2)
   - Phase 2 : Préparation (S3-S6)
   - Phase 3 : Tests (S7-S9)
   - Phase 4 : Migration PROD (S10)
   - Phase 5 : Clôture (S11-S12)

2. **Planning Détaillé** :
   - Tableau des tâches avec durées, dates, responsables

3. **Jalons (Milestones)** :
   - Points de contrôle clés avec critères de validation

**Exemple de Jalon** :
```
🏁 M3 : Tests validés (S9-J5)
Critères :
- 100% des tests passent avec succès
- 0 anomalie bloquante
- PV de recette signé
Décisionnaire : Responsable Qualité
```

#### 1.6 Budget

**Structure du budget** :
- Ressources Humaines (80-90% du budget)
- Logiciels et Licences
- Infrastructure
- Formations
- Contingence (10% recommandé)

**Présentation** :
- Tableau avec postes de dépenses
- Pourcentages
- Total

---

### 2. ORGANISATION DU PROJET

#### 2.1 Structure de Gouvernance

**Instances à définir** :
1. **COPIL** (Comité de Pilotage)
   - Fréquence : Bimensuelle
   - Rôle : Décisions stratégiques

2. **COTECH** (Comité Technique)
   - Fréquence : Hebdomadaire
   - Rôle : Résolution problèmes techniques

3. **Stand-up quotidien**
   - Fréquence : Quotidienne
   - Rôle : Coordination équipe

#### 2.2 Moyens et Ressources

**3 types de ressources** :
- Ressources Humaines (voir 1.4)
- Ressources Matérielles (serveurs, postes, stockage)
- Ressources Logicielles (outils, licences)

#### 2.3 Communication

**Plan de Communication** :

| Public | Information | Fréquence | Canal |
|--------|-------------|-----------|-------|
| COPIL | Tableau de bord | Bimensuel | Réunion |
| Équipe | Avancement | Quotidien | Stand-up |
| Utilisateurs | Maintenance | J-7, J-1 | Email |

---

### 3. MANAGEMENT DE LA QUALITÉ

#### 3.1 Politique Qualité

**Principes qualité à définir** :
1. Satisfaction client
2. Prévention plutôt que correction
3. Amélioration continue
4. Traçabilité

#### 3.2 Processus Qualité

**Revues de Projet** :

| Revue | Quand | Quoi | Qui |
|-------|-------|------|-----|
| Cadrage | Fin S2 | Validation périmètre | COPIL |
| Conception | Fin S6 | Validation architecture | COTECH |
| Tests | Fin S9 | Validation tests | Resp. Qualité |
| GO/NO-GO | S10-J1 | Décision migration | COPIL |
| Clôture | Fin S12 | Bilan projet | COPIL |

**Audits** :
- Audit de conformité au PAQ
- Audit de code
- Audit de sécurité
- Audit documentaire

#### 3.3 Indicateurs Qualité (KPI)

**KPI essentiels** :

| Indicateur | Formule | Cible | Seuil Alerte |
|------------|---------|-------|--------------|
| Avancement planning | Réel/Prévu | ≥ 95% | < 90% |
| Dérive budgétaire | (Réel-Prévu)/Prévu | ≤ 5% | > 10% |
| Taux tests OK | Tests OK/Total | 100% | < 95% |
| Anomalies critiques | Comptage | 0 | ≥ 1 |

---

### 4. GESTION DE LA DOCUMENTATION

#### 4.1 Documents du Projet

**3 catégories** :
1. **Documents de Management** : Note de cadrage, PAQ, Planning, etc.
2. **Documents Techniques** : DAT, Procédures, Configurations
3. **Documents de Tests** : Plan de tests, Cahiers de recette, Rapports

**Créez un tableau** :

| Document | Responsable | Version | Statut |
|----------|-------------|---------|--------|
| PAQ | Resp. Qualité | 1.0 | Validé |
| Procédure migration | Ing. Système | 1.0 | En cours |
| ... | ... | ... | ... |

#### 4.2 Gestion Documentaire

**À définir** :
- Règles de nommage des fichiers
- Gestion des versions (0.x, 1.0, 1.x, 2.0)
- Cycle de vie (Brouillon → Revue → Validé → Diffusé → Archivé)
- Stockage et partage (SharePoint, Confluence, Drive)

**Exemple de nommage** :
```
[TYPE]_[PROJET]_[NOM]_v[VERSION]_[DATE].ext
Exemple : PLAN_APACHE_Migration_v1.0_20260203.docx
```

---

### 5. GESTION DE LA CONFIGURATION

#### 5.1 Périmètre de la Configuration

**Éléments de Configuration (CI)** :

| ID | Élément | Version Actuelle | Version Cible |
|----|---------|------------------|---------------|
| CI-01 | Apache HTTP Server | 2.4.3 | 2.4.6 |
| CI-02 | mod_ssl | 2.4.3 | 2.4.6 |
| ... | ... | ... | ... |

#### 5.2 Gestion des Environnements

**4 environnements standards** :

| Environnement | Usage | Promotion |
|---------------|-------|-----------|
| DEV | Développement | → TEST |
| TEST | Tests unitaires/intégration | → PREPROD |
| PREPROD | Recette, tests de charge | → PROD |
| PROD | Production | - |

#### 5.3 Gestion des Changements

**Procédure RFC** (Request For Change) :
1. Demande de changement
2. Analyse d'impact
3. Validation
4. Implémentation
5. Vérification
6. Clôture

**Classification** :
- Mineur (validation COTECH)
- Majeur (validation COPIL)
- Critique (validation immédiate)

#### 5.4 Gestion des Sauvegardes

**Plan de sauvegarde** :

| Quoi | Quand | Rétention | Localisation |
|------|-------|-----------|--------------|
| Config Apache | Avant migration | 6 mois | NAS + Externe |
| Données apps | J-1 | 1 an | NAS + Externe |
| Système complet | Avant migration | 3 mois | SAN |

---

### 6. GESTION DES TESTS

#### 6.1 Stratégie de Tests

**Pyramide de Tests** :
```
         🔺 Tests d'Acceptation (UAT)
        🔺🔺 Tests Système (E2E)
       🔺🔺🔺 Tests d'Intégration
      🔺🔺🔺🔺 Tests Unitaires
```

**Niveaux de tests** :
1. Tests Unitaires (composants isolés)
2. Tests d'Intégration (interactions)
3. Tests Système (bout en bout)
4. Tests de Performance (charge, stress)
5. Tests de Sécurité (vulnérabilités)
6. Tests d'Acceptation (validation métier)

#### 6.2 Plan de Tests Détaillé

**Pour chaque niveau, créez un tableau** :

| ID | Cas de test | Description | Critère de succès |
|----|-------------|-------------|-------------------|
| TU-01 | Démarrage Apache | Vérifier démarrage | Service actif |
| TU-02 | Arrêt Apache | Vérifier arrêt | Service arrêté |
| ... | ... | ... | ... |

**Tests de Performance** :
- Définir les métriques (temps réponse, req/sec, CPU, RAM)
- Définir les cibles
- Définir les outils (JMeter, Gatling, etc.)

#### 6.3 Critères d'Acceptation

**3 types** :
1. **Critères Fonctionnels** : Fonctionnalités OK, 0 régression
2. **Critères Non-Fonctionnels** : Performance, Sécurité, Disponibilité
3. **Critères Opérationnels** : Documentation, Formation, Procédures

#### 6.4 Gestion des Résultats

**Reporting** :
- Rapport quotidien pendant phase de tests
- Dashboard temps réel
- PV de recette final

---

### 7. GESTION DES ANOMALIES

#### 7.1 Processus

**Cycle de vie** :
Détection → Création → Analyse → Priorisation → Correction → Test → Clôture

#### 7.2 Classification

**Gravité** :
- Bloquant : Empêche l'utilisation
- Critique : Impact majeur
- Majeur : Impact significatif
- Mineur : Impact limité
- Cosmétique : Esthétique

**Priorité** : Combinaison Gravité × Urgence

#### 7.3 Suivi

**Outil** : Jira / Mantis / Excel

**Indicateurs** :
- Nombre d'anomalies par gravité
- Délai moyen de résolution
- Taux de réouverture

#### 7.4 Critères de Blocage

**La migration sera bloquée si** :
- ❌ 1 anomalie bloquante ouverte
- ❌ Plus de 2 anomalies critiques
- ❌ Taux de réussite tests < 95%

---

### 8. GESTION DES RISQUES

**Référence à la Partie A** :

Cette section fait le lien avec votre travail de la Partie A.

**À inclure** :
- Processus de gestion des risques (Identification → Analyse → Évaluation → Traitement → Suivi)
- Référence explicite à la Matrice de Risques (Partie A)
- Revue des risques (fréquence, responsable)
- Tableau de bord des risques

**Exemple** :
```
La gestion des risques suit le processus défini par la norme ISO 31000.
L'analyse détaillée des risques (SWOT, hiérarchisation, matrice) est
présentée dans le document "Analyse de Risques" (Partie A du TP).

Les risques seront revus hebdomadairement en COTECH, et les risques
critiques feront l'objet d'un suivi quotidien.
```

---

### 9. CRITÈRES D'ACCEPTATION

#### 9.1 Critères Techniques

**Fonctionnels** :
- [ ] Apache 2.4.6 opérationnel
- [ ] 100% tests fonctionnels OK
- [ ] 0 régression

**Performance** :
- [ ] Temps réponse ≤ 150ms
- [ ] Capacité ≥ 1000 req/s

**Sécurité** :
- [ ] 0 CVE critique
- [ ] Grade SSL A+

**Disponibilité** :
- [ ] Uptime ≥ 99.9%

#### 9.2 Critères Projet

**Documentation** :
- [ ] DAT validé
- [ ] Procédures rédigées
- [ ] REX rédigé

**Formation** :
- [ ] 100% équipes formées

#### 9.3 Critères Métier

**Conformité** :
- [ ] Conformité ISO 27001
- [ ] Satisfaction utilisateurs ≥ 90%

#### 9.4 Grille d'Acceptation

**Tableau de validation globale** :

| Domaine | Poids | Validé | Score |
|---------|-------|--------|-------|
| Fonctionnel | 25% | ☑ | 25 |
| Performance | 20% | ☑ | 20 |
| Sécurité | 25% | ☑ | 25 |
| Disponibilité | 15% | ☑ | 15 |
| Documentation | 10% | ☑ | 10 |
| Formation | 5% | ☑ | 5 |
| **TOTAL** | **100%** | | **100** |

**Critère global** : Score ≥ 90%

---

### 10. SUIVI ET CONTRÔLE

#### 10.1 Tableaux de Bord

**Dashboard Projet** (hebdomadaire) :

**Avancement** :
| Indicateur | Cible | Réalisé | Écart |
|------------|-------|---------|-------|
| Planning | 40% | 38% | -2% |
| Budget | 24k€ | 22k€ | -2k€ |

**Qualité** :
| Indicateur | Cible | Réalisé | Statut |
|------------|-------|---------|--------|
| Anomalies bloquantes | 0 | 0 | 🟢 |
| Taux tests OK | 100% | 98% | 🟡 |

**Dashboard Tests** (quotidien pendant phase tests) :

| Catégorie | Total | Passés | % Réussite |
|-----------|-------|--------|------------|
| Tests Unitaires | 50 | 50 | 100% |
| Tests Intégration | 80 | 78 | 98% |
| ... | ... | ... | ... |

#### 10.2 Reporting

**3 types de rapports** :
1. **Rapport Hebdomadaire** (Équipe + COTECH)
   - Format : Email + Doc (2-3 pages)
   - Contenu : Avancement, blocages, décisions, actions

2. **Rapport COPIL** (Bimensuel)
   - Format : PowerPoint (10-15 slides)
   - Contenu : Situation globale (RAG), planning, budget, décisions

3. **Rapport de Clôture** (Fin projet)
   - Format : Document Word (20-30 pages)
   - Contenu : Synthèse, bilan, REX, recommandations

#### 10.3 Réunions

**Planning des réunions** :

| Réunion | Fréquence | Durée | Participants |
|---------|-----------|-------|--------------|
| Stand-up | Quotidien | 15 min | Équipe |
| COTECH | Hebdomadaire | 1h | Équipe tech |
| COPIL | Bimensuel | 1h | COPIL |

#### 10.4 Alertes et Escalade

**Seuils d'alerte** :

| Indicateur | Seuil | Action |
|------------|-------|--------|
| Dérive planning | > 5% | Alert CP → COPIL |
| Dérive budget | > 10% | Alert Sponsor |
| Anomalie bloquante | ≥ 1 | Réunion crise |

**Processus d'escalade** :
```
Niveau 1 : Chef de Projet
    ↓ (si non résolu sous 24h)
Niveau 2 : COTECH
    ↓ (si non résolu sous 48h)
Niveau 3 : COPIL
    ↓ (si impact entreprise)
Niveau 4 : Direction
```

---

## 📊 Conseils de Présentation

### Pour un Document Word

1. **Page de garde** :
   - Titre : "Plan d'Assurance Qualité (PAQ)"
   - Sous-titre : "Projet de montée de version Apache 2.4.3 vers 2.4.6"
   - Votre nom et prénom
   - Date

2. **Table des matières** :
   - Utilisez les styles de titre (Titre 1, Titre 2, etc.)
   - Insérez une table des matières automatique

3. **Mise en forme** :
   - Police : Arial ou Calibri, taille 11-12
   - Titres en gras, plus grande taille
   - Utilisez des tableaux pour structurer
   - Ajoutez des icônes/émojis pour rendre vivant (✅ ❌ 🟢 🟡 🟠 🔴)
   - Numérotez les pages

4. **Longueur** :
   - 20-30 pages recommandées
   - N'hésitez pas à détailler

### Pour une Présentation PowerPoint

1. **Page de garde** :
   - Slide 1 : Titre + Nom + Date
   - Slide 2 : Sommaire

2. **Structure** :
   - 1 section du PAQ = 1-2 slides
   - Utilisez des bullet points
   - Visuels : schémas, tableaux, graphiques

3. **Design** :
   - Template professionnel
   - Couleurs cohérentes
   - Peu de texte par slide (règle du 6×6 : max 6 bullets, 6 mots/bullet)

4. **Longueur** :
   - 15-20 slides recommandées

---

## ✅ Checklist Avant Remise

### Contenu
- [ ] Les 10 sections du PAQ sont présentes
- [ ] Section 1 : Présentation complète (contexte, périmètre, objectifs, acteurs, planning, budget)
- [ ] Section 2 : Organisation définie (gouvernance, ressources, communication)
- [ ] Section 3 : Management qualité détaillé (politique, processus, KPI)
- [ ] Section 4 : Documentation listée et gestion définie
- [ ] Section 5 : Configuration et environnements décrits
- [ ] Section 6 : Stratégie de tests complète avec plan détaillé
- [ ] Section 7 : Gestion des anomalies expliquée
- [ ] Section 8 : Référence à la Partie A pour les risques
- [ ] Section 9 : Critères d'acceptation définis
- [ ] Section 10 : Suivi et contrôle structuré
- [ ] Annexes (glossaire, contacts, références)

### Cohérence
- [ ] Le PAQ est cohérent avec l'Analyse de Risques (Partie A)
- [ ] Les acteurs cités sont cohérents dans tout le document
- [ ] Le planning est cohérent (jalons, durées)
- [ ] Le budget est cohérent avec les ressources

### Qualité
- [ ] Orthographe et grammaire vérifiées
- [ ] Mise en page professionnelle et soignée
- [ ] Tableaux bien formatés et lisibles
- [ ] Numérotation des sections cohérente
- [ ] Nom du fichier : `NOM_Prenom_PAQ.docx` ou `.pptx`

### Adaptation au Projet
- [ ] Tous les éléments sont spécifiques au projet Apache (pas de généralités)
- [ ] Les exemples sont réalistes et adaptés
- [ ] Les chiffres sont cohérents (durées, coûts, effectifs)

---

## 💡 Astuces pour Réussir

1. **Utilisez le template fourni** : Le fichier `PAQ_Template.md` contient tous les éléments nécessaires. Adaptez-le à votre contexte.

2. **Soyez spécifique** : Évitez les généralités. Tous les éléments doivent être adaptés au projet Apache.

3. **Soyez réaliste** : Les chiffres (durées, coûts, effectifs) doivent être cohérents et réalistes.

4. **Soyez professionnel** : Le PAQ est un document officiel. Soignez la forme autant que le fond.

5. **Faites le lien avec la Partie A** : Votre PAQ doit référencer explicitement votre analyse de risques.

6. **Structurez bien** : Utilisez la structure à 10 sections. C'est un standard reconnu.

7. **Visuels** : N'hésitez pas à utiliser des tableaux, des schémas, des graphiques pour clarifier.

8. **Relisez** : Faites relire votre PAQ par une autre personne si possible.

---

## 📚 Ressources Utiles

### Normes et Référentiels
- **ISO 9001** : Management de la qualité
- **ISO 10006** : Management de la qualité dans les projets
- **PMBOK Guide** (PMI) : Référentiel de gestion de projet
- **PRINCE2** : Méthodologie de gestion de projet

### Outils
- **Microsoft Word** : Rédaction du PAQ
- **Microsoft PowerPoint** : Présentation du PAQ
- **Microsoft Project / Excel** : Planning et suivi
- **Diagrammes** : Lucidchart, Draw.io

### Exemples de PAQ
- Recherchez "Plan Assurance Qualité exemple" sur Internet
- Consultez des exemples de PAQ dans votre entreprise (si stage/alternance)

---

## 🎓 Critères d'Évaluation (Probables)

Voici ce que votre enseignant évaluera probablement :

### Fond (60%)
- **Complétude** (20%) : Toutes les sections sont présentes et détaillées
- **Cohérence** (15%) : Le PAQ est cohérent (acteurs, planning, budget)
- **Adaptation** (15%) : Spécifique au projet Apache (pas un PAQ générique)
- **Qualité** (10%) : Pertinence des choix, réalisme

### Forme (20%)
- **Présentation** (10%) : Mise en page, lisibilité, professionnalisme
- **Orthographe** (10%) : Français correct, pas de fautes

### Lien avec Partie A (20%)
- **Cohérence** (10%) : Le PAQ et l'Analyse de Risques sont alignés
- **Référencement** (10%) : Le PAQ fait référence explicite à la Partie A

---

## 📧 Questions Fréquentes

**Q1 : Dois-je inventer des noms pour les acteurs ?**
R : Vous pouvez utiliser [Nom] ou inventer des noms fictifs, ou utiliser des intitulés de poste.

**Q2 : Le planning doit-il être ultra-détaillé ?**
R : Un niveau de détail raisonnable suffit. 20-30 tâches principales sont largement suffisantes.

**Q3 : Dois-je créer de vrais documents (Procédures, etc.) ?**
R : Non. Le PAQ liste les documents à créer, mais vous n'avez pas à les produire réellement.

**Q4 : Combien de pages doit faire mon PAQ ?**
R : Pour un Word : 20-30 pages. Pour un PowerPoint : 15-20 slides. Mais la qualité prime sur la quantité.

**Q5 : Puis-je m'inspirer d'exemples trouvés sur Internet ?**
R : Oui, mais adaptez-les impérativement au projet Apache. Un PAQ générique sera mal noté.

**Q6 : Dois-je détailler tous les tests ?**
R : Donnez quelques exemples de tests pour chaque niveau (5-10 tests par niveau suffisent). L'exhaustivité n'est pas requise.

---

**Bon courage pour votre PAQ ! 🚀**

*N'oubliez pas : un bon PAQ est un PAQ qui serait réellement utilisable sur un vrai projet !*
