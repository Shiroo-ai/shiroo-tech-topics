# 🏗️  Shiroo - Gouvernance Technique

Board de pilotage des chantiers techniques du projet Shiroo. Ce repository sert de référentiel vivant pour documenter, prioriser et suivre l'évolution de notre architecture et de nos choix techniques.

## 🎯 Objectif

Ce board centralise l'ensemble des chantiers techniques de Shiroo et fonctionne comme un système d'Architecture Decision Records (ADR) vivant. Il nous permet de :

- Maintenir une vision claire de notre roadmap technique
- Documenter nos décisions et construire notre mémoire organisationnelle
- Prioriser les sujets lors de nos phases de cool down
- Éviter de rouvrir des débats déjà tranchés
- Partager la connaissance technique au sein de l'équipe

## 📊 Structure du Board

Le board est organisé en colonnes qui représentent le cycle de vie d'un chantier technique :

### 📥 Backlog / Ideas
Toutes les idées de chantiers techniques remontées par l'équipe, sans analyse approfondie, en attente de priorisation.

### 🔍 To Study / In Analysis
Chantiers en cours d'investigation avec une personne assignée pour étudier la faisabilité, explorer les options et documenter les critères de décision.

### ⏸️ On Hold
Sujets validés techniquement mais mis en pause avec une raison documentée, en attente du bon contexte pour être relancés.

### ✅ Accepted / Ready to Dev
Décisions actées avec specs techniques prêtes, prêt à être découpé en tasks et planifié dans un prochain cool down.

### ❌ Rejected / Not Now
Chantiers refusés avec la justification de la décision documentée pour garder la mémoire des réflexions et éviter de rouvrir le débat.

### 🚧 In Progress
Chantiers actuellement en développement, sortis du backlog et activement travaillés par l'équipe.

### ✨ Done
Chantiers implémentés, déployés en production et documentés avec un lien vers l'ADR ou la documentation finale.

## 🚀 Comment contribuer

### Proposer un nouveau chantier

1. Créez une nouvelle issue en utilisant le template "tech-topic"
2. Remplissez au minimum les sections "Métadonnées" et "Contexte & Problème"

### Faire avancer un chantier

Chaque transition entre colonnes nécessite de compléter certaines sections du template :

**Backlog → To Study**
- Assigner un champion qui portera l'analyse
- Commencer à remplir la section "Phase d'Étude"

**To Study → Accepted/Rejected/On Hold**
- Compléter l'analyse des options
- Remplir la section "Décision" avec la justification
- Mettre à jour le statut et la date de décision

**Accepted → Ready to Dev**
- Compléter la section "Implémentation"
- Découper en tâches techniques
- Identifier les dépendances

**Ready to Dev → In Progress**
- Créer les issues/PRs de développement liées
- Commencer l'implémentation

**In Progress → Done**
- Déployer en production
- Compléter la section "Bilan Post-Implémentation"
- Créer l'ADR final si nécessaire

## 📝 Template d'Issue

Chaque chantier technique suit un template structuré qui évolue au fil de son avancement. 
Le template couvre :

- **Métadonnées** : Impact, Effort, Catégorie, Champion, Deadline
- **Contexte & Problème** : Pourquoi ce chantier ?
- **Phase d'Étude** : Options, critères de décision, ressources
- **Décision** : Choix retenu et justification
- **Implémentation** : Découpage technique, dépendances, plan de rollout
- **Bilan** : Résultats obtenus et leçons apprises

## 🎲 Priorisation lors des Cool Downs

Lors de chaque phase de cool down, nous sélectionnons les chantiers à traiter en nous basant sur :

1. **Impact business/technique** : Quelle valeur apporte ce chantier ?
2. **Effort estimé** : Avons-nous les ressources nécessaires ?
3. **Dépendances** : Y a-t-il des bloquants externes ?
4. **Dette technique** : Ce chantier réduit-il notre dette ?
5. **Opportunité** : Le timing est-il favorable ?

Les chantiers "Ready to Dev" avec le meilleur ratio Impact/Effort sont priorisés.

## 🏷️ Labels & Catégories

Utilisez ces labels pour catégoriser les chantiers :

- `performance` : Optimisations de performance
- `scalabilite` : Passage à l'échelle
- `dette-technique` : Réduction de la dette
- `securite` : Sécurité & conformité
- `dx` : Developer Experience
- `infrastructure` : Infra & DevOps
- `architecture` : Changements architecturaux

## 📚 Bonnes Pratiques

### Pour les propositions (Backlog)
- Soyez concis mais explicite sur le problème
- Pas besoin de solution détaillée à ce stade
- Indiquez pourquoi c'est important maintenant

### Pour les analyses (To Study)
- Explorez au moins 2-3 options différentes
- Incluez des liens vers des POC, benchmarks, articles
- Documentez les critères de décision avant de choisir
- Impliquez les personnes concernées dans l'analyse

### Pour les décisions (Accepted/Rejected)
- Justifiez toujours votre décision, même pour un rejet
- Un "Rejected" bien documenté a autant de valeur qu'un "Accepted"
- Pour les "On Hold", précisez la condition de déblocage

### Pour l'implémentation (Ready to Dev / In Progress)
- Découpez en tâches réalistes
- Identifiez les dépendances techniques et humaines
- Prévoyez un plan de rollout progressif si nécessaire

### Pour le bilan (Done)
- Documentez les résultats obtenus (métriques)
- Notez les apprentissages pour les futurs chantiers
- Créez un ADR formel si le chantier est structurant

## 🤝 Ownership & Responsabilités

- **CTO** : Valide les décisions Accepted/Rejected
- **Champions** : Portent l'analyse et la documentation d'un chantier spécifique
- **Équipe tech** : Propose des chantiers, participe aux analyses et à l'implémentation, priorise les cool downs
- **Tous** : Peuvent commenter et enrichir les discussions sur les issues
