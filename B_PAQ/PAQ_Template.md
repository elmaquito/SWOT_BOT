# Plan d'Assurance Qualité (PAQ) - Template
## Projet : Montée de version Apache 2.4.3 vers 2.4.6

---

# TABLE DES MATIÈRES

1. [Présentation du Projet](#1-présentation-du-projet)
2. [Organisation du Projet](#2-organisation-du-projet)
3. [Management de la Qualité](#3-management-de-la-qualité)
4. [Gestion de la Documentation](#4-gestion-de-la-documentation)
5. [Gestion de la Configuration](#5-gestion-de-la-configuration)
6. [Gestion des Tests](#6-gestion-des-tests)
7. [Gestion des Anomalies](#7-gestion-des-anomalies)
8. [Gestion des Risques](#8-gestion-des-risques)
9. [Critères d'Acceptation](#9-critères-dacceptation)
10. [Suivi et Contrôle](#10-suivi-et-contrôle)

---

## 1. PRÉSENTATION DU PROJET

### 1.1 Contexte

#### Contexte Général
Le projet s'inscrit dans une démarche d'amélioration continue de la sécurité et des performances de l'infrastructure web de l'entreprise. La version actuelle d'Apache (2.4.3) présente des vulnérabilités connues et ne bénéficie plus d'un support optimal.

#### Historique
- **2012** : Mise en production d'Apache 2.4.3
- **2013-2025** : Maintenance corrective uniquement
- **Janvier 2026** : Audit de sécurité révélant des vulnérabilités critiques
- **Février 2026** : Décision de migration vers Apache 2.4.6

#### Justification du Projet
- Correction de 12 vulnérabilités CVE critiques
- Amélioration des performances (gain estimé : 15-20%)
- Conformité aux standards de sécurité ISO 27001
- Alignement avec la politique de mise à jour de l'entreprise

### 1.2 Périmètre

#### Périmètre Fonctionnel
**Inclus** :
- ✅ Migration du serveur web Apache de 2.4.3 vers 2.4.6
- ✅ Mise à jour des modules Apache compatibles
- ✅ Tests de validation fonctionnelle et de performance
- ✅ Documentation technique et utilisateur
- ✅ Formation des équipes d'exploitation

**Exclus** :
- ❌ Migration des applications web hébergées (sauf tests de compatibilité)
- ❌ Modification de l'infrastructure réseau
- ❌ Changement de système d'exploitation
- ❌ Optimisation applicative

#### Périmètre Technique
- **Serveurs concernés** : 
  - Serveur Web Production (PROD-WEB-01)
  - Serveur Web Pré-production (PREPROD-WEB-01)
  - Serveur Web Test (TEST-WEB-01)
- **OS** : Linux RHEL 7.9
- **Applications hébergées** : 5 applications web critiques
- **Volumétrie** : ~50 000 requêtes/jour

#### Périmètre Géographique
- Site principal : Paris La Défense
- Site de secours : Lyon (DR)

### 1.3 Objectifs

#### Objectifs Stratégiques
1. **Sécurité** : Éliminer 100% des vulnérabilités critiques identifiées
2. **Performance** : Améliorer le temps de réponse de 15% minimum
3. **Conformité** : Atteindre 100% de conformité ISO 27001
4. **Disponibilité** : Maintenir un taux de disponibilité ≥ 99.9%

#### Objectifs Opérationnels
1. Réaliser la migration sans perte de données
2. Limiter l'indisponibilité à 4 heures maximum
3. Former 100% des équipes d'exploitation
4. Documenter l'ensemble des procédures

#### Objectifs Qualité (SMART)
| Objectif | Indicateur | Cible | Échéance |
|----------|-----------|-------|----------|
| Taux de réussite des tests | % tests OK | 100% | J-5 |
| Temps d'indisponibilité | Heures | ≤ 4h | J-Jour |
| Taux de régression | Nombre | 0 | J+7 |
| Formation équipes | % formés | 100% | J-10 |
| Documentation complète | % couverture | 100% | J+15 |

### 1.4 Acteurs du Projet

#### Comité de Pilotage (COPIL)
| Nom | Rôle | Responsabilités | Disponibilité |
|-----|------|-----------------|---------------|
| [Nom] | Sponsor / DSI | • Validation budget<br>• Arbitrages stratégiques<br>• Communication direction | 10% |
| [Nom] | Responsable Production | • Validation planning<br>• Gestion des ressources<br>• Décision GO/NO-GO | 15% |
| [Nom] | RSSI | • Validation sécurité<br>• Conformité | 10% |

#### Équipe Projet
| Nom | Rôle | Responsabilités | Disponibilité |
|-----|------|-----------------|---------------|
| [Nom] | Chef de Projet | • Pilotage global<br>• Planning<br>• Budget<br>• Reporting | 80% |
| [Nom] | Architecte Technique | • Choix techniques<br>• Validation conception<br>• Revue de code | 50% |
| [Nom] | Ingénieur Système Senior | • Migration technique<br>• Configuration Apache<br>• Tests système | 100% |
| [Nom] | Ingénieur Système Junior | • Support migration<br>• Documentation<br>• Tests | 80% |
| [Nom] | Responsable Qualité | • Suivi PAQ<br>• Tests qualité<br>• Audits | 40% |
| [Nom] | Administrateur Sécurité | • Tests sécurité<br>• Audit vulnérabilités<br>• Validation conformité | 30% |

#### Parties Prenantes
| Nom/Équipe | Rôle | Implication |
|------------|------|-------------|
| Équipe Dev Application A | Utilisateur | Tests de validation applicative |
| Équipe Support N1/N2 | Support | Formation, support post-migration |
| Équipe Réseau | Contributeur | Configuration pare-feu, LB |
| Direction Métier | Décisionnaire | Validation fenêtre de maintenance |

#### Matrice RACI

| Activité | Chef Projet | Archi Tech | Ing. Sys | Resp. Qualité | RSSI | COPIL |
|----------|-------------|------------|----------|---------------|------|-------|
| Planification | **A** | C | C | I | I | **R** |
| Conception technique | C | **R/A** | C | I | C | I |
| Migration | **A** | C | **R** | I | I | I |
| Tests | **A** | I | C | **R** | C | I |
| Validation sécurité | C | C | C | C | **R/A** | I |
| Formation | **A/R** | I | C | I | I | I |
| Validation finale | C | C | C | C | C | **R/A** |

*Légende : R=Réalisateur, A=Approbateur, C=Consulté, I=Informé*

### 1.5 Planning

#### Macro-Planning (Phases)

```
Phase 1 : Initialisation [S1-S2] (2 semaines)
├── Cadrage
├── Constitution équipe
└── Kick-off

Phase 2 : Préparation [S3-S6] (4 semaines)
├── Analyse technique
├── Plan de tests
├── Préparation environnements
└── Formation équipe

Phase 3 : Tests [S7-S9] (3 semaines)
├── Tests environnement TEST
├── Tests environnement PREPROD
├── Tests de charge
└── Tests de sécurité

Phase 4 : Migration PROD [S10] (1 semaine)
├── Sauvegarde complète
├── Migration serveur PROD
├── Tests de validation
└── Mise en service

Phase 5 : Clôture [S11-S12] (2 semaines)
├── Surveillance renforcée
├── Documentation finale
├── Retour d'expérience
└── Clôture administrative
```

#### Planning Détaillé

| ID | Tâche | Durée | Début | Fin | Responsable | Livrables |
|----|-------|-------|-------|-----|-------------|-----------|
| 1 | Phase Initialisation | 10j | S1-J1 | S2-J5 | Chef Projet | |
| 1.1 | Cadrage projet | 3j | S1-J1 | S1-J3 | Chef Projet | Note de cadrage |
| 1.2 | Constitution équipe | 2j | S1-J4 | S1-J5 | Chef Projet | Équipe constituée |
| 1.3 | Kick-off projet | 1j | S2-J1 | S2-J1 | Chef Projet | CR Kick-off |
| 1.4 | Élaboration PAQ | 4j | S2-J2 | S2-J5 | Resp. Qualité | PAQ v1.0 |
| 2 | Phase Préparation | 20j | S3-J1 | S6-J5 | Archi Tech | |
| 2.1 | Analyse compatibilité modules | 5j | S3-J1 | S3-J5 | Ing. Système | Rapport compatibilité |
| 2.2 | Conception procédure migration | 3j | S4-J1 | S4-J3 | Archi Tech | Procédure migration |
| 2.3 | Préparation environnements | 5j | S4-J1 | S4-J5 | Ing. Système | Env. TEST/PREPROD |
| 2.4 | Élaboration plan de tests | 4j | S4-J4 | S5-J2 | Resp. Qualité | Plan de tests |
| 2.5 | Formation équipe | 3j | S5-J3 | S5-J5 | Chef Projet | Équipe formée |
| ... | ... | ... | ... | ... | ... | ... |

#### Jalons Clés (Milestones)

| Jalon | Date | Critères de validation | Décisionnaire |
|-------|------|------------------------|---------------|
| 🏁 M1 : Projet cadré | S2-J5 | PAQ validé, équipe constituée | COPIL |
| 🏁 M2 : Environnements prêts | S6-J5 | TEST/PREPROD opérationnels | Archi Tech |
| 🏁 M3 : Tests validés | S9-J5 | 100% tests OK, 0 bloquant | Resp. Qualité |
| 🏁 M4 : GO/NO-GO migration | S10-J1 | Comité décision | COPIL |
| 🏁 M5 : Migration réussie | S10-J3 | PROD opérationnel | Chef Projet |
| 🏁 M6 : Projet clôturé | S12-J5 | Tous livrables validés | COPIL |

#### Fenêtre de Migration PROD
- **Date** : Samedi S10 (à confirmer)
- **Heure début** : 22h00
- **Heure fin prévue** : 02h00 (J+1)
- **Heure limite rollback** : 04h00 (J+1)
- **Astreinte** : 48h post-migration

### 1.6 Budget

#### Budget Prévisionnel

| Poste | Détail | Quantité | Coût Unitaire | Total | % |
|-------|--------|----------|---------------|-------|---|
| **Ressources Humaines** | | | | **52 000 €** | **87%** |
| Chef de Projet | 80% × 12 sem | 48j | 600 €/j | 28 800 € | 48% |
| Architecte Technique | 50% × 12 sem | 30j | 700 €/j | 21 000 € | 35% |
| Ing. Système Senior | 100% × 4 sem | 20j | 550 €/j | 11 000 € | 18% |
| Ing. Système Junior | 80% × 4 sem | 16j | 450 €/j | 7 200 € | 12% |
| Resp. Qualité | 40% × 10 sem | 20j | 600 €/j | 12 000 € | 20% |
| Admin. Sécurité | 30% × 6 sem | 9j | 650 €/j | 5 850 € | 10% |
| **Logiciels & Licences** | | | | **3 000 €** | **5%** |
| Outils de tests de charge | 3 mois | | | 2 000 € | 3% |
| Outils monitoring | 3 mois | | | 1 000 € | 2% |
| **Infrastructure** | | | | **2 000 €** | **3%** |
| Serveur de test | Location 3 mois | | | 1 500 € | 3% |
| Stockage sauvegardes | 500 Go | | | 500 € | 1% |
| **Formations** | | | | **1 500 €** | **3%** |
| Formation Apache 2.4.6 | 2 jours × 3 pers | | | 1 500 € | 3% |
| **Contingence (10%)** | | | | **5 850 €** | **10%** |
| Risques et imprévus | | | | 5 850 € | 10% |
| | | | **TOTAL** | **60 000 €** | **100%** |

#### Suivi Budgétaire
- Budget initial : 60 000 €
- Contingence : 5 850 €
- Budget consommé (au [date]) : [X] €
- Reste à engager : [X] €

---

## 2. ORGANISATION DU PROJET

### 2.1 Structure de Gouvernance

#### Instances de Pilotage

**1. Comité de Pilotage (COPIL)**
- **Fréquence** : Bimensuelle (toutes les 2 semaines)
- **Durée** : 1h
- **Participants** : Sponsor, Responsable Production, RSSI, Chef de Projet
- **Objectifs** :
  - Valider les orientations stratégiques
  - Suivre l'avancement global
  - Arbitrer les décisions majeures
  - Valider les jalons

**2. Comité Technique (COTECH)**
- **Fréquence** : Hebdomadaire
- **Durée** : 1h
- **Participants** : Architecte, Ingénieurs Système, Resp. Qualité, Admin. Sécu
- **Objectifs** :
  - Résoudre les problèmes techniques
  - Valider les choix d'architecture
  - Coordonner les activités techniques
  - Suivre les risques techniques

**3. Réunion d'Équipe**
- **Fréquence** : Quotidienne (stand-up)
- **Durée** : 15 min
- **Participants** : Toute l'équipe projet
- **Objectifs** :
  - Point d'avancement quotidien
  - Identification des blocages
  - Coordination des tâches du jour

### 2.2 Moyens et Ressources

#### Ressources Humaines
Voir section 1.4 "Acteurs du Projet"

#### Ressources Matérielles
- 3 serveurs (TEST, PREPROD, PROD)
- Infrastructure de stockage pour sauvegardes
- Outils de monitoring et supervision
- Postes de travail pour l'équipe projet

#### Ressources Logicielles
- Apache 2.4.6 (version cible)
- Outils de tests : JMeter, Selenium, OWASP ZAP
- Outils de monitoring : Nagios, Grafana
- Outils de gestion : Jira, Confluence, Git

### 2.3 Communication

#### Plan de Communication

| Public | Information | Fréquence | Canal | Responsable |
|--------|-------------|-----------|-------|-------------|
| COPIL | Tableau de bord projet | Bimensuel | Réunion + Email | Chef Projet |
| Équipe projet | Avancement quotidien | Quotidien | Stand-up | Chef Projet |
| Parties prenantes | Jalons importants | À chaque jalon | Email | Chef Projet |
| Utilisateurs finaux | Maintenance programmée | J-7, J-1 | Email + Intranet | Chef Projet |
| Support N1/N2 | Changements techniques | J-3 | Formation | Ing. Système |
| Direction | Synthèse mensuelle | Mensuel | Rapport | Sponsor |

#### Templates de Communication
- Compte-rendu COPIL
- Compte-rendu COTECH
- Rapport d'avancement hebdomadaire
- Flash info (communication utilisateurs)
- Note de service (maintenance)

---

## 3. MANAGEMENT DE LA QUALITÉ

### 3.1 Politique Qualité

#### Principes Qualité
1. **Satisfaction client** : Répondre aux besoins exprimés et implicites
2. **Prévention** : Anticiper les problèmes plutôt que les corriger
3. **Amélioration continue** : Capitaliser sur les retours d'expérience
4. **Traçabilité** : Documenter toutes les décisions et actions

#### Objectifs Qualité
- Zéro défaut critique en production
- Taux de satisfaction utilisateur ≥ 90%
- Respect du planning à ±5%
- Respect du budget à ±10%

### 3.2 Processus Qualité

#### Revues de Projet

**1. Revue de Cadrage**
- **Quand** : Fin de phase initialisation (S2-J5)
- **Quoi** : Validation du périmètre, planning, budget, PAQ
- **Qui** : COPIL
- **Livrables** : PAQ validé, Note de cadrage signée

**2. Revue de Conception**
- **Quand** : Fin de phase préparation (S6-J5)
- **Quoi** : Validation de l'architecture et des procédures
- **Qui** : COTECH + Architecte
- **Livrables** : Dossier de conception validé

**3. Revue de Tests**
- **Quand** : Fin de phase tests (S9-J5)
- **Quoi** : Validation de tous les résultats de tests
- **Qui** : Resp. Qualité + COTECH
- **Livrables** : Rapport de tests, PV de recette

**4. Revue GO/NO-GO**
- **Quand** : Avant migration PROD (S10-J1)
- **Quoi** : Décision de lancement de la migration
- **Qui** : COPIL
- **Livrables** : Décision GO/NO-GO documentée

**5. Revue de Clôture**
- **Quand** : Fin de projet (S12-J5)
- **Quoi** : Bilan du projet, REX
- **Qui** : COPIL + Équipe projet
- **Livrables** : Rapport de clôture, REX

#### Audits Qualité

| Audit | Périmètre | Fréquence | Auditeur | Référentiel |
|-------|-----------|-----------|----------|-------------|
| Audit de conformité | Respect du PAQ | Mi-projet | Resp. Qualité | PAQ |
| Audit de code | Scripts de migration | Avant tests | Architecte | Coding standards |
| Audit de sécurité | Configuration Apache | Avant PROD | RSSI | ISO 27001 |
| Audit documentaire | Complétude doc | Fin projet | Resp. Qualité | Checklist doc |

### 3.3 Indicateurs Qualité (KPI)

| Indicateur | Formule | Cible | Seuil Alerte | Fréquence |
|------------|---------|-------|--------------|-----------|
| Avancement planning | Réel vs Prévu | ≥ 95% | < 90% | Hebdo |
| Dérive budgétaire | (Réel - Prévu)/Prévu | ≤ 5% | > 10% | Hebdo |
| Taux de tests OK | Tests OK / Tests totaux | 100% | < 95% | À chaque test |
| Nb anomalies critiques | Comptage | 0 | ≥ 1 | Quotidien |
| Taux de disponibilité | Uptime / Total | ≥ 99.9% | < 99.5% | Post-migration |
| Temps de réponse | Moyenne ms | ≤ 150ms | > 200ms | Post-migration |
| Satisfaction équipe | Survey 1-10 | ≥ 8 | < 6 | Fin projet |

---

## 4. GESTION DE LA DOCUMENTATION

### 4.1 Documents du Projet

#### Documents de Management

| Document | Responsable | Version | Statut | Diffusion |
|----------|-------------|---------|--------|-----------|
| Note de cadrage | Chef Projet | 1.0 | Validé | COPIL |
| Plan d'Assurance Qualité (PAQ) | Resp. Qualité | 1.0 | Validé | Équipe + COPIL |
| Plan de Management des Risques | Chef Projet | 1.0 | En cours | Équipe + COPIL |
| Plan de Communication | Chef Projet | 1.0 | Validé | Équipe |
| Planning détaillé | Chef Projet | 1.2 | En cours | Équipe |
| Budget prévisionnel | Chef Projet | 1.0 | Validé | COPIL |

#### Documents Techniques

| Document | Responsable | Version | Statut | Diffusion |
|----------|-------------|---------|--------|-----------|
| Dossier d'Architecture Technique (DAT) | Architecte | 1.0 | En cours | Équipe technique |
| Procédure de migration | Ing. Système | 1.0 | En cours | Équipe technique |
| Procédure de rollback | Ing. Système | 1.0 | En cours | Équipe technique |
| Configuration Apache 2.4.6 | Ing. Système | 1.0 | À créer | Équipe technique |
| Rapport d'analyse de compatibilité | Ing. Système | 1.0 | À créer | Équipe + Archi |

#### Documents de Tests

| Document | Responsable | Version | Statut | Diffusion |
|----------|-------------|---------|--------|-----------|
| Plan de Tests | Resp. Qualité | 1.0 | En cours | Équipe |
| Cahier de recette | Resp. Qualité | 1.0 | À créer | Équipe + Métier |
| Rapport de tests unitaires | Ing. Système | - | À créer | Équipe technique |
| Rapport de tests d'intégration | Ing. Système | - | À créer | Équipe technique |
| Rapport de tests de charge | Ing. Perf | - | À créer | Équipe + Archi |
| Rapport de tests de sécurité | Admin Sécu | - | À créer | Équipe + RSSI |
| PV de recette | Resp. Qualité | - | À créer | COPIL |

#### Documents de Clôture

| Document | Responsable | Version | Statut | Diffusion |
|----------|-------------|---------|--------|-----------|
| Documentation d'exploitation | Ing. Système | 1.0 | À créer | Exploitation |
| Manuel utilisateur (si applicable) | Chef Projet | 1.0 | À créer | Utilisateurs |
| Guide de dépannage | Ing. Système | 1.0 | À créer | Support N2 |
| Rapport de clôture | Chef Projet | 1.0 | À créer | COPIL |
| Retour d'expérience (REX) | Chef Projet | 1.0 | À créer | Équipe + COPIL |

### 4.2 Gestion Documentaire

#### Règles de Nommage
```
[TYPE]_[PROJET]_[NOM]_v[VERSION]_[DATE].ext

Exemples :
- PLAN_APACHE_Migration_v1.0_20260203.docx
- PROC_APACHE_Rollback_v1.2_20260215.pdf
- RAPP_APACHE_Tests_Charge_v1.0_20260225.xlsx
```

#### Gestion des Versions

| Version | Type de modification |
|---------|---------------------|
| 0.x | Brouillon, travail en cours |
| 1.0 | Première version validée |
| 1.x | Modifications mineures (corrections, précisions) |
| 2.0 | Modifications majeures (restructuration) |

#### Cycle de Vie des Documents
1. **Création** : Rédaction initiale (statut : Brouillon)
2. **Revue** : Relecture par pairs (statut : En revue)
3. **Validation** : Approbation par responsable (statut : Validé)
4. **Diffusion** : Distribution aux destinataires (statut : Diffusé)
5. **Archivage** : Fin de vie (statut : Archivé)

#### Stockage et Partage
- **Outil** : SharePoint / Confluence / Drive partagé
- **Arborescence** :
  ```
  Projet_Apache_Migration/
  ├── 01_Management/
  ├── 02_Technique/
  ├── 03_Tests/
  ├── 04_Documentation/
  └── 05_Cloture/
  ```
- **Droits d'accès** : Matrice définie par le chef de projet
- **Sauvegarde** : Quotidienne, rétention 1 an

---

## 5. GESTION DE LA CONFIGURATION

### 5.1 Périmètre de la Configuration

#### Éléments de Configuration (CI)

| ID | Élément | Version Actuelle | Version Cible | Responsable |
|----|---------|------------------|---------------|-------------|
| CI-01 | Apache HTTP Server | 2.4.3 | 2.4.6 | Ing. Système |
| CI-02 | mod_ssl | 2.4.3 | 2.4.6 | Ing. Système |
| CI-03 | mod_proxy | 2.4.3 | 2.4.6 | Ing. Système |
| CI-04 | httpd.conf | v1.0 | v2.0 | Ing. Système |
| CI-05 | ssl.conf | v1.0 | v2.0 | Ing. Système |
| CI-06 | Scripts de démarrage | v1.0 | v1.1 | Ing. Système |
| CI-07 | Certificats SSL | 2024 | 2024 (inchangé) | Admin Sécu |

### 5.2 Gestion des Environnements

#### Environnements

| Environnement | Usage | Infrastructure | Données | MAJ |
|---------------|-------|----------------|---------|-----|
| **DEV** | Développement scripts | VM locale | Fictives | À la demande |
| **TEST** | Tests unitaires/intégration | Serveur dédié | Anonymisées | Hebdomadaire |
| **PREPROD** | Recette, tests de charge | Iso-PROD | Copie PROD J-1 | Avant tests |
| **PROD** | Production | Serveurs production | Réelles | J-Jour |

#### Stratégie de Promotion

```
DEV → TEST → PREPROD → PROD

Critères de passage :
- DEV → TEST : Validation développeur
- TEST → PREPROD : 100% tests unitaires OK
- PREPROD → PROD : PV de recette + GO COPIL
```

### 5.3 Gestion des Changements

#### Procédure de Gestion des Changements

1. **Demande de changement** : Formulaire RFC (Request For Change)
2. **Analyse d'impact** : Technique + Planning + Budget
3. **Validation** : COTECH si mineur, COPIL si majeur
4. **Implémentation** : Selon procédure
5. **Vérification** : Tests
6. **Communication** : Parties prenantes
7. **Clôture** : Mise à jour documentation

#### Classification des Changements

| Type | Définition | Validateur | Délai |
|------|------------|------------|-------|
| **Mineur** | Correction, ajustement | COTECH | 2j |
| **Majeur** | Impact planning/budget | COPIL | 1 sem |
| **Critique** | Impact sécurité/dispo | COPIL + RSSI | Immédiat |

### 5.4 Gestion des Sauvegardes

#### Plan de Sauvegarde

| Quoi | Quand | Méthode | Rétention | Localisation |
|------|-------|---------|-----------|--------------|
| Configuration Apache | Avant migration | Tar.gz | 6 mois | NAS + Externe |
| Données applications | J-1 migration | Dump DB | 1 an | NAS + Externe |
| Système complet | Avant migration | Snapshot VM | 3 mois | SAN |
| Logs | Quotidien | Rsync | 3 mois | Serveur logs |

#### Tests de Restauration
- Fréquence : Avant migration (obligatoire)
- Responsable : Ing. Système Senior
- Validation : Architecte Technique
- Durée maximale de restauration : 30 minutes

---

## 6. GESTION DES TESTS

### 6.1 Stratégie de Tests

#### Pyramide de Tests

```
         🔺 Tests d'Acceptation
        🔺🔺 Tests Système (E2E)
       🔺🔺🔺 Tests d'Intégration
      🔺🔺🔺🔺 Tests Unitaires
```

#### Niveaux de Tests

| Niveau | Objectif | Environnement | Responsable | % Couverture |
|--------|----------|---------------|-------------|--------------|
| **Tests Unitaires** | Vérifier chaque composant isolé | DEV/TEST | Ing. Système | 100% |
| **Tests d'Intégration** | Vérifier interactions composants | TEST | Ing. Système | 100% |
| **Tests Système** | Vérifier le système complet | PREPROD | Resp. Qualité | 100% |
| **Tests de Performance** | Vérifier charge et temps réponse | PREPROD | Ing. Perf | 100% |
| **Tests de Sécurité** | Vérifier vulnérabilités | PREPROD | Admin Sécu | 100% |
| **Tests d'Acceptation** | Validation métier | PREPROD | Métier + Qualité | 100% |

### 6.2 Plan de Tests Détaillé

#### Tests Unitaires

| ID | Cas de test | Description | Critère de succès |
|----|-------------|-------------|-------------------|
| TU-01 | Démarrage Apache 2.4.6 | Vérifier démarrage service | Service actif, PID créé |
| TU-02 | Arrêt Apache 2.4.6 | Vérifier arrêt propre | Service arrêté, pas de processus orphelin |
| TU-03 | Reload configuration | Vérifier rechargement config | Config rechargée sans coupure |
| TU-04 | Module mod_ssl | Vérifier chargement mod_ssl | Module listé dans httpd -M |
| TU-05 | Module mod_proxy | Vérifier chargement mod_proxy | Module listé dans httpd -M |
| TU-06 | Test syntaxe httpd.conf | Vérifier syntaxe config | httpd -t retourne OK |
| TU-07 | Logs error.log | Vérifier écriture logs erreur | Log créé, écriture OK |
| TU-08 | Logs access.log | Vérifier écriture logs accès | Log créé, format correct |

#### Tests d'Intégration

| ID | Cas de test | Description | Critère de succès |
|----|-------------|-------------|-------------------|
| TI-01 | Connexion HTTP | Requête HTTP simple | Code 200, contenu OK |
| TI-02 | Connexion HTTPS | Requête HTTPS | Code 200, certificat valide |
| TI-03 | Virtual Hosts | Test de tous les VHosts | Tous VHosts répondent |
| TI-04 | Proxy inverse | Test reverse proxy | Requêtes proxifiées OK |
| TI-05 | Authentification | Test auth Basic/Digest | Auth fonctionne |
| TI-06 | Compression GZIP | Test compression | Contenu compressé |
| TI-07 | Cache | Test mise en cache | Headers cache corrects |
| TI-08 | Redirections | Test règles redirect | Redirections OK |

#### Tests Système (End-to-End)

| ID | Cas de test | Description | Critère de succès |
|----|-------------|-------------|-------------------|
| TS-01 | Application Web A | Test complet App A | Toutes fonctionnalités OK |
| TS-02 | Application Web B | Test complet App B | Toutes fonctionnalités OK |
| TS-03 | Application Web C | Test complet App C | Toutes fonctionnalités OK |
| TS-04 | Application Web D | Test complet App D | Toutes fonctionnalités OK |
| TS-05 | Application Web E | Test complet App E | Toutes fonctionnalités OK |
| TS-06 | Scénarios utilisateurs | 20 scénarios métier | 100% des scénarios OK |
| TS-07 | API REST | Tests API complète | Tous endpoints OK |
| TS-08 | WebSockets | Test connexions WS | Connexions stables |

#### Tests de Performance

| ID | Cas de test | Métrique | Cible | Outil |
|----|-------------|----------|-------|-------|
| TP-01 | Charge nominale | Temps réponse moyen | < 150ms | JMeter |
| TP-02 | Charge haute | Temps réponse P95 | < 300ms | JMeter |
| TP-03 | Montée en charge | Temps stabilisation | < 5min | JMeter |
| TP-04 | Charge continue | CPU/RAM | < 70% | Grafana |
| TP-05 | Pic de charge | Nb req/sec | > 1000 | JMeter |
| TP-06 | Test endurance | Stabilité 24h | Aucune dégradation | JMeter |
| TP-07 | Test stress | Point de rupture | > 2000 req/s | JMeter |

**Scénario de charge** :
- Utilisateurs simultanés : 500
- Durée : 1 heure
- Profil : Montée progressive (0-500 en 10min), plateau (40min), descente (10min)

#### Tests de Sécurité

| ID | Cas de test | Vulnérabilité testée | Outil | Critère |
|----|-------------|----------------------|-------|---------|
| TSec-01 | Scan vulnérabilités | CVEs connues Apache 2.4.3 | Nessus | 0 critique |
| TSec-02 | Injection SQL | SQLi | OWASP ZAP | 0 détectée |
| TSec-03 | XSS | Cross-Site Scripting | OWASP ZAP | 0 détectée |
| TSec-04 | CSRF | Cross-Site Request Forgery | Burp Suite | 0 détectée |
| TSec-05 | Headers sécurité | Headers HTTP | curl | Tous headers OK |
| TSec-06 | SSL/TLS | Configuration SSL | SSLLabs | Note A+ |
| TSec-07 | Authentification | Tests auth | Manuel | Robuste |
| TSec-08 | Exposition info | Information disclosure | Manuel | Aucune info |

#### Tests de Non-Régression

| ID | Cas de test | Référence | Critère |
|----|-------------|-----------|---------|
| TNR-01 | Fonctionnalité A | Comportement v2.4.3 | Identique |
| TNR-02 | Fonctionnalité B | Comportement v2.4.3 | Identique |
| TNR-03 | Performance | Baseline v2.4.3 | ≥ 100% |
| TNR-04 | Logs | Format v2.4.3 | Compatible |

### 6.3 Critères d'Acceptation Globaux

#### Critères Fonctionnels
- ✅ 100% des tests unitaires passent
- ✅ 100% des tests d'intégration passent
- ✅ 100% des tests système passent
- ✅ Toutes les applications fonctionnent normalement
- ✅ Aucune régression détectée

#### Critères Non-Fonctionnels
- ✅ Performance : Temps réponse moyen ≤ 150ms
- ✅ Performance : P95 ≤ 300ms
- ✅ Disponibilité : Uptime ≥ 99.9%
- ✅ Sécurité : 0 vulnérabilité critique
- ✅ Sécurité : Note SSLLabs ≥ A

#### Critères Opérationnels
- ✅ Documentation complète et validée
- ✅ Équipes formées (100%)
- ✅ Procédures de rollback testées
- ✅ Sauvegardes validées et testées
- ✅ Monitoring opérationnel

### 6.4 Gestion des Résultats

#### Reporting
- Rapport de tests quotidien (pendant phase de tests)
- Dashboard de tests en temps réel (Tableau Excel / Outil CI)
- Rapport de synthèse pour chaque jalon
- PV de recette final

#### Traçabilité
- Chaque test est tracé dans un outil (Jira, Excel, TestRail)
- Lien test ↔ exigence
- Historique des exécutions
- Capture d'écran / logs en cas d'échec

---

## 7. GESTION DES ANOMALIES

### 7.1 Processus de Gestion des Anomalies

#### Cycle de Vie d'une Anomalie

```
[Détection] → [Création] → [Analyse] → [Priorisation] → [Correction] → [Test] → [Clôture]
```

1. **Détection** : Identification de l'anomalie
2. **Création** : Saisie dans l'outil de suivi
3. **Analyse** : Investigation de la cause racine
4. **Priorisation** : Évaluation gravité + urgence
5. **Correction** : Développement du correctif
6. **Test** : Vérification de la correction
7. **Clôture** : Validation et fermeture

### 7.2 Classification des Anomalies

#### Gravité

| Niveau | Définition | Exemple | Action |
|--------|------------|---------|--------|
| **Bloquant** | Empêche l'utilisation | Service inaccessible | Correction immédiate |
| **Critique** | Impact majeur | Perte de données | Correction J+1 |
| **Majeur** | Impact significatif | Fonction importante KO | Correction semaine |
| **Mineur** | Impact limité | Affichage incorrect | Correction planifiée |
| **Cosmétique** | Esthétique | Faute orthographe | Backlog |

#### Priorité

| Priorité | Gravité | Urgence | Délai de correction |
|----------|---------|---------|---------------------|
| **P1** | Bloquant | Immédiate | Immédiat (< 4h) |
| **P2** | Critique | Élevée | 24h |
| **P3** | Majeur | Moyenne | 1 semaine |
| **P4** | Mineur | Faible | 1 mois |
| **P5** | Cosmétique | Très faible | Backlog |

### 7.3 Suivi des Anomalies

#### Outil de Suivi
- **Outil** : Jira / Mantis / Excel (selon contexte)
- **Champs obligatoires** :
  - ID unique
  - Titre descriptif
  - Description détaillée
  - Gravité
  - Priorité
  - Statut
  - Responsable
  - Date de détection
  - Date de résolution cible
  - Environnement

#### Statuts
- 🔴 **Ouvert** : Anomalie détectée, non traitée
- 🟡 **En cours** : Correction en cours
- 🟠 **À tester** : Correctif développé, en attente de test
- 🔵 **Retestée** : Test en cours
- 🟢 **Fermé** : Corrigée et validée
- ⚫ **Rejeté** : Non reproductible ou pas une anomalie

#### Indicateurs
- Nombre d'anomalies ouvertes par gravité
- Délai moyen de résolution
- Taux de réouverture
- Taux de détection (par phase)

### 7.4 Critères de Blocage

#### Critères de Blocage de Migration

La migration vers la PROD sera bloquée si :
- ❌ 1 anomalie bloquante ouverte
- ❌ Plus de 2 anomalies critiques ouvertes
- ❌ Plus de 5 anomalies majeures ouvertes
- ❌ Taux de réussite des tests < 95%

---

## 8. GESTION DES RISQUES

### 8.1 Processus de Gestion des Risques

#### Cycle de Gestion des Risques

```
[Identification] → [Analyse] → [Évaluation] → [Traitement] → [Suivi]
```

### 8.2 Référence

**Voir document annexe** : 
- `A_Analyse_Risques/SWOT_Analysis_Template.md`
- `A_Analyse_Risques/Risk_Matrix_Template.md`

Les risques identifiés, hiérarchisés et avec leurs actions de mitigation sont détaillés dans la Matrice de Risques (Partie A du TP).

### 8.3 Suivi des Risques

#### Revue des Risques
- **Fréquence** : Hebdomadaire (COTECH)
- **Responsable** : Chef de Projet
- **Participants** : Équipe projet
- **Actions** :
  - Mise à jour du statut des risques
  - Identification de nouveaux risques
  - Suivi des actions de mitigation
  - Escalade si nécessaire

#### Tableau de Bord des Risques
- Top 5 des risques critiques
- Évolution de la criticité
- Taux de réalisation des actions
- Nouveaux risques identifiés

---

## 9. CRITÈRES D'ACCEPTATION

### 9.1 Critères d'Acceptation Technique

#### Fonctionnels
- [ ] Apache 2.4.6 installé et opérationnel sur tous les environnements
- [ ] Tous les modules requis chargés et fonctionnels
- [ ] Configuration migrée et validée
- [ ] Toutes les applications web opérationnelles
- [ ] 100% des tests fonctionnels passent avec succès
- [ ] Aucune régression fonctionnelle détectée

#### Performance
- [ ] Temps de réponse moyen ≤ 150ms (amélioration par rapport à 2.4.3)
- [ ] Temps de réponse P95 ≤ 300ms
- [ ] Capacité de traitement ≥ 1000 requêtes/seconde
- [ ] Utilisation CPU ≤ 70% en charge nominale
- [ ] Utilisation RAM ≤ 70% en charge nominale
- [ ] Test de charge sur 24h sans dégradation

#### Sécurité
- [ ] 0 vulnérabilité critique (CVE)
- [ ] 0 vulnérabilité élevée non acceptée
- [ ] SSL/TLS configuré avec grade A+ (SSLLabs)
- [ ] Tous les headers de sécurité présents
- [ ] Tests de pénétration passés avec succès
- [ ] Audit de sécurité validé par le RSSI

#### Disponibilité
- [ ] Temps d'indisponibilité migration ≤ 4 heures
- [ ] Service opérationnel 24/7 post-migration
- [ ] Taux de disponibilité ≥ 99.9% (sur 30 jours post-migration)
- [ ] Pas d'incident majeur dans les 7 jours post-migration
- [ ] Monitoring opérationnel et alertes configurées

### 9.2 Critères d'Acceptation Projet

#### Documentation
- [ ] Dossier d'Architecture Technique (DAT) validé
- [ ] Procédures d'exploitation rédigées et validées
- [ ] Guide de dépannage disponible
- [ ] Toutes les configurations documentées
- [ ] Documentation utilisateur (si applicable) livrée
- [ ] Retour d'expérience (REX) rédigé

#### Formation
- [ ] 100% des équipes d'exploitation formées
- [ ] Support N1/N2 briefé sur les changements
- [ ] Documentation de formation disponible
- [ ] Évaluation post-formation > 80%

#### Processus
- [ ] Procédure de rollback testée et validée
- [ ] Plan de reprise d'activité (PRA) mis à jour
- [ ] Procédures de sauvegarde/restauration validées
- [ ] Monitoring et alerting opérationnels
- [ ] Astreinte définie pour J+0 à J+7

### 9.3 Critères d'Acceptation Métier

#### Continuité de Service
- [ ] Toutes les applications métier fonctionnelles
- [ ] Pas d'impact utilisateur post-migration
- [ ] Satisfaction utilisateurs ≥ 90%
- [ ] Pas de ticket support critique lié à la migration

#### Conformité
- [ ] Conformité ISO 27001 validée
- [ ] Exigences réglementaires respectées
- [ ] Politique de sécurité SI respectée
- [ ] Audit qualité passé avec succès

### 9.4 Grille d'Acceptation Finale

| Domaine | Critères | Poids | Validé | Commentaires |
|---------|----------|-------|--------|--------------|
| **Fonctionnel** | Tests OK, 0 régression | 25% | [ ] | |
| **Performance** | Temps réponse, charge | 20% | [ ] | |
| **Sécurité** | 0 vuln. critique, audit OK | 25% | [ ] | |
| **Disponibilité** | Uptime ≥ 99.9% | 15% | [ ] | |
| **Documentation** | Complète et validée | 10% | [ ] | |
| **Formation** | 100% équipes formées | 5% | [ ] | |
| | **TOTAL** | **100%** | | |

**Critère de validation globale** : Score ≥ 90% ET aucun critère bloquant

---

## 10. SUIVI ET CONTRÔLE

### 10.1 Tableaux de Bord

#### Dashboard Projet (Hebdomadaire)

**Avancement**
| Indicateur | Cible | Réalisé | Écart | Tendance |
|------------|-------|---------|-------|----------|
| Planning (%) | 40% | 38% | -2% | 🟢 |
| Budget (k€) | 24k€ | 22k€ | -2k€ | 🟢 |
| Tests passés | 150 | 142 | -8 | 🟡 |

**Qualité**
| Indicateur | Cible | Réalisé | Statut |
|------------|-------|---------|--------|
| Anomalies bloquantes | 0 | 0 | 🟢 |
| Anomalies critiques | ≤2 | 1 | 🟢 |
| Taux tests OK | 100% | 98% | 🟡 |

**Risques**
| Top 5 Risques | Criticité | Tendance | Actions |
|---------------|-----------|----------|---------|
| R01 - Régression | 15 | ↘️ | En cours |
| R02 - Incompatibilité | 16 | → | Planifié |
| R05 - Tests insuffisants | 12 | ↗️ | En cours |

#### Dashboard Tests (Quotidien - Phase Tests)

| Catégorie | Total | Passés | Échecs | KO | % Réussite |
|-----------|-------|--------|--------|-----|------------|
| Tests Unitaires | 50 | 50 | 0 | 0 | 100% |
| Tests Intégration | 80 | 78 | 2 | 0 | 98% |
| Tests Système | 120 | 115 | 3 | 2 | 96% |
| Tests Performance | 10 | 8 | 2 | 0 | 80% |
| Tests Sécurité | 15 | 15 | 0 | 0 | 100% |
| **TOTAL** | **275** | **266** | **7** | **2** | **97%** |

### 10.2 Reporting

#### Rapport Hebdomadaire

**Destinataires** : Équipe projet + COTECH

**Contenu** :
1. Résumé exécutif
2. Avancement par phase
3. Points bloquants
4. Décisions prises
5. Actions à venir
6. Indicateurs clés
7. Risques & Anomalies

**Format** : Email + Document (2-3 pages max)

#### Rapport COPIL (Bimensuel)

**Destinataires** : COPIL

**Contenu** :
1. Situation globale (RAG status: Red/Amber/Green)
2. Avancement planning & budget
3. Jalons atteints et à venir
4. Top 5 risques
5. Top 5 anomalies
6. Décisions requises
7. Recommandations

**Format** : Présentation PowerPoint (10-15 slides)

#### Rapport de Clôture

**Destinataires** : COPIL + Équipe projet + Parties prenantes

**Contenu** :
1. Synthèse du projet
2. Objectifs atteints
3. Bilan planning & budget
4. Indicateurs finaux
5. Points forts / Difficultés rencontrées
6. Retour d'expérience (REX)
7. Recommandations pour projets futurs
8. Remerciements

**Format** : Document Word (20-30 pages)

### 10.3 Réunions de Suivi

#### Planning des Réunions

| Réunion | Fréquence | Durée | Participants | Objectif |
|---------|-----------|-------|--------------|----------|
| Stand-up | Quotidien | 15 min | Équipe projet | Coordination quotidienne |
| COTECH | Hebdomadaire | 1h | Équipe technique | Décisions techniques |
| COPIL | Bimensuel | 1h | COPIL | Pilotage stratégique |
| Revue Risques | Hebdomadaire | 30 min | Équipe + CP | Suivi risques |
| Point Qualité | Hebdomadaire | 30 min | Resp. Qualité + CP | Suivi qualité |

#### Stand-up Quotidien (Daily Scrum)

**Format** :
- Chaque membre répond à 3 questions :
  1. Qu'ai-je fait hier ?
  2. Que vais-je faire aujourd'hui ?
  3. Quels sont mes blocages ?

### 10.4 Alertes et Escalade

#### Seuils d'Alerte

| Indicateur | Seuil Alerte | Action | Destinataire |
|------------|--------------|--------|--------------|
| Dérive planning | > 5% | Alert CP | CP → COPIL |
| Dérive budget | > 10% | Alert Sponsor | CP → Sponsor |
| Anomalie bloquante | ≥ 1 | Réunion crise | Équipe + COTECH |
| Tests KO | > 5% | Réunion technique | COTECH |
| Risque critique | Nouveau | Analyse immédiate | CP + Équipe |

#### Processus d'Escalade

```
Niveau 1 : Chef de Projet
    ↓ (si non résolu sous 24h ou décision majeure)
Niveau 2 : COTECH
    ↓ (si non résolu sous 48h ou impact stratégique)
Niveau 3 : COPIL
    ↓ (si impact entreprise)
Niveau 4 : Direction
```

---

## ANNEXES

### Annexe A : Glossaire

| Terme | Définition |
|-------|------------|
| Apache | Serveur web HTTP open source |
| COPIL | Comité de Pilotage |
| COTECH | Comité Technique |
| CVE | Common Vulnerabilities and Exposures |
| DAT | Dossier d'Architecture Technique |
| GO/NO-GO | Décision de lancer ou non la migration |
| KPI | Key Performance Indicator |
| PAQ | Plan d'Assurance Qualité |
| PREPROD | Environnement de pré-production |
| PROD | Environnement de production |
| RACI | Responsible, Accountable, Consulted, Informed |
| REX | Retour d'Expérience |
| RFC | Request For Change |
| Rollback | Retour à la version précédente |
| RSSI | Responsable Sécurité des Systèmes d'Information |
| SWOT | Strengths, Weaknesses, Opportunities, Threats |
| UAT | User Acceptance Testing |

### Annexe B : Modèles de Documents

- Modèle de compte-rendu COPIL
- Modèle de rapport d'avancement
- Modèle de fiche d'anomalie
- Modèle de RFC (Request For Change)
- Modèle de PV de recette

### Annexe C : Contacts

| Rôle | Nom | Email | Téléphone |
|------|-----|-------|-----------|
| Chef de Projet | [Nom] | [email] | [tél] |
| Sponsor | [Nom] | [email] | [tél] |
| Architecte | [Nom] | [email] | [tél] |
| RSSI | [Nom] | [email] | [tél] |
| Astreinte (J+0 à J+7) | [Nom] | [email] | [tél] |

### Annexe D : Planning Détaillé Gantt

*À insérer : Diagramme de Gantt complet avec dépendances*

### Annexe E : Matrice des Risques

*Voir document annexe : A_Analyse_Risques/Risk_Matrix_Template.md*

### Annexe F : Références

- Apache HTTP Server Documentation 2.4.6
- ISO/IEC 27001:2013 - Sécurité de l'information
- PMBOK Guide (Project Management Body of Knowledge)
- ITIL v4 - Service Management
- CVE Database - https://cve.mitre.org/

---

## APPROBATIONS

| Rôle | Nom | Signature | Date |
|------|-----|-----------|------|
| Chef de Projet | [Nom] | | |
| Responsable Qualité | [Nom] | | |
| Architecte Technique | [Nom] | | |
| Sponsor / DSI | [Nom] | | |
| RSSI | [Nom] | | |

---

## HISTORIQUE DES VERSIONS

| Version | Date | Auteur | Description |
|---------|------|--------|-------------|
| 0.1 | [Date] | [Nom] | Création initiale |
| 0.5 | [Date] | [Nom] | Première version complète |
| 1.0 | [Date] | [Nom] | Version validée COPIL |

---

**Fin du Plan d'Assurance Qualité (PAQ)**

*Document confidentiel - Usage interne uniquement*
