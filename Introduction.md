<html><head></head><body><h1>Gestion de Projet — Slack Clone</h1>
<blockquote>
<p><strong>Plateforme de Communication Collaborative en Temps Réel</strong><br>
Documentation Technique et Organisationnelle | Version 1.0 | 2024-2025</p>
</blockquote>
<hr>
<h2> Vue d'Ensemble</h2>
<p>Bienvenue sur le Wiki de gestion de projet du <strong>Slack Clone</strong>, une plateforme complète de collaboration en temps réel développée dans le cadre du TP3 de Gestion de Projet Logiciel.</p>
<h3>Résumé Exécutif</h3>
<p>Ce projet implémente une solution de communication d'équipe moderne basée sur l'architecture <strong>MERN</strong> (MongoDB, Express, React, Node.js), intégrant des services professionnels pour offrir une expérience utilisateur riche et performante.</p>
<p><strong>Technologies principales</strong> :</p>
<ul>
<li><strong>Stream</strong> : Infrastructure de messagerie temps réel</li>
<li><strong>Stream Video</strong> : Solution d'appels vidéo et audio WebRTC</li>
<li><strong>Clerk</strong> : Système d'authentification sécurisé (OAuth, JWT)</li>
<li><strong>Inngest</strong> : Gestion de jobs asynchrones et workflows</li>
<li><strong>Sentry</strong> : Monitoring applicatif et tracking d'erreurs</li>
</ul>
<p><strong>Infrastructure</strong> :</p>
<ul>
<li>Conteneurisation via <strong>Docker</strong> et <strong>Docker Compose</strong></li>
<li>Pipeline CI/CD automatisé avec <strong>GitHub Actions</strong></li>
<li>Déploiement cloud sur <strong>Microsoft Azure</strong> (Web Apps)</li>
</ul>
<hr>
<h2> Navigation de la Documentation</h2>
<h3>Documentation Fonctionnelle</h3>

Page | Description
-- | --
Présentation | Contexte, objectifs et fonctionnalités du projet
User Story Template | Modèle standardisé pour la rédaction des user stories
User Stories | Product backlog complet avec toutes les user stories
Sprint Backlog | Planification des sprints et priorisation
Bilan du Projet | Réalisations, rétrospective et perspectives


<hr>
<h2> Démarrage Rapide</h2>
<h3>Pour les Développeurs</h3>
<ol>
<li>
<p><strong>Cloner le repository</strong></p>
<pre><code class="language-bash">git clone https://github.com/its-abdou/slack-clone.git
cd slack-clone
</code></pre>
</li>
<li>
<p><strong>Consulter le guide d'installation</strong></p>
<ul>
<li>Voir la page <a href="https://claude.ai/chat/Installation">Installation &amp; Démarrage</a></li>
</ul>
</li>
<li>
<p><strong>Lire les conventions de code</strong></p>
<ul>
<li>Convention de branches : feature/, bugfix/, hotfix/</li>
<li>Convention de commits : Conventional Commits</li>
<li>Process de Pull Request</li>
</ul>
</li>
</ol>
<h3>Pour les Évaluateurs</h3>
<ol>
<li><strong>Consulter la présentation</strong> : <a href="https://claude.ai/chat/Pr%C3%A9sentation">Présentation</a></li>
<li><strong>Explorer l'architecture</strong> : <a href="https://claude.ai/chat/Architecture">Architecture</a></li>
<li><strong>Examiner les user stories</strong> : <a href="https://claude.ai/chat/User-Stories">User Stories</a></li>
<li><strong>Évaluer le bilan</strong> : <a href="https://claude.ai/chat/Bilan-Projet">Bilan du Projet</a></li>
</ol>
<hr>
<h2> Contact et Support</h2>
<h3>Équipe Projet</h3>
<ul>
<li><strong>Email</strong> : [votre.email@institution.fr]</li>
<li><strong>Repository Issues</strong> : <a href="https://github.com/its-abdou/slack-clone/issues/new">Ouvrir une issue</a></li>
</ul>
<h3>Encadrement Académique</h3>
<ul>
<li><strong>Encadrant</strong> : [Nom de l'encadrant]</li>
<li><strong>Institution</strong> : [Nom de l'institution]</li>
<li><strong>Année Académique</strong> : 2024-2025</li>
</ul>
<hr>
<h2> Notes Importantes</h2>
<blockquote>
<p><strong>Documentation vivante</strong> : Cette documentation est maintenue à jour tout au long du projet. Consultez régulièrement pour les dernières informations.</p>
</blockquote>
<blockquote>
<p><strong>Contributions</strong> : Pour contribuer à cette documentation, consultez la page <a href="https://claude.ai/chat/Contributions">Contributions</a> ou ouvrez une Pull Request.</p>
</blockquote>
<blockquote>
<p><strong>Versions</strong> :</p>
<ul>
<li>Version actuelle : 1.0</li>
<li>Dernière mise à jour : [Date]</li>
<li>Prochain release : [Date si applicable]</li>
</ul>
</blockquote>
<hr>
<p><strong>Licence</strong> : Ce projet est développé dans un cadre académique.</p>
<p><strong>Copyright</strong> © 2024-2025 | Équipe Slack Clone | [ENPO PRIME]</p></body></html># Gestion de Projet — Slack Clone

> **Plateforme de Communication Collaborative en Temps Réel**  
> Documentation Technique et Organisationnelle | Version 1.0 | 2024-2025

---

##  Vue d'Ensemble

Bienvenue sur le Wiki de gestion de projet du **Slack Clone**, une plateforme complète de collaboration en temps réel développée dans le cadre du TP3 de Gestion de Projet Logiciel.

### Résumé Exécutif

Ce projet implémente une solution de communication d'équipe moderne basée sur l'architecture **MERN** (MongoDB, Express, React, Node.js), intégrant des services professionnels pour offrir une expérience utilisateur riche et performante.

**Technologies principales** :
- **Stream** : Infrastructure de messagerie temps réel
- **Stream Video** : Solution d'appels vidéo et audio WebRTC
- **Clerk** : Système d'authentification sécurisé (OAuth, JWT)
- **Inngest** : Gestion de jobs asynchrones et workflows
- **Sentry** : Monitoring applicatif et tracking d'erreurs

**Infrastructure** :
- Conteneurisation via **Docker** et **Docker Compose**
- Pipeline CI/CD automatisé avec **GitHub Actions**
- Déploiement cloud sur **Microsoft Azure** (Web Apps)

---

##  Navigation de la Documentation

### Documentation Fonctionnelle

| Page | Description |
|------|-------------|
| [**[Présentation](https://claude.ai/chat/Pr%C3%A9sentation)**](Présentation) | Contexte, objectifs et fonctionnalités du projet |
| [**[User Story Template](https://claude.ai/chat/User-Story-Template)**](User-Story-Template) | Modèle standardisé pour la rédaction des user stories |
| [**[User Stories](https://claude.ai/chat/User-Stories)**](User-Stories) | Product backlog complet avec toutes les user stories |
| [**[Sprint Backlog](https://claude.ai/chat/Sprint-Backlog)**](Sprint-Backlog) | Planification des sprints et priorisation |
| [**[Bilan du Projet](https://claude.ai/chat/Bilan-Projet)**](Bilan-Projet) | Réalisations, rétrospective et perspectives |

### Documentation Technique

| Page | Description |
|------|-------------|
| [**[Architecture](https://claude.ai/chat/Architecture)**](Architecture) | Architecture système, stack technique et diagrammes |
| [**[Installation & Démarrage](https://claude.ai/chat/Installation)**](Installation) | Guide complet d'installation locale et Docker |
| [**[Tests](https://claude.ai/chat/Tests)**](Tests) | Stratégie de test, cas de test et résultats |
| [**[CI/CD & Déploiement](https://claude.ai/chat/CI-CD-Deployment)**](CI-CD-Deployment) | Pipeline d'intégration continue et déploiement |

### Gestion de Projet

| Page | Description |
|------|-------------|
| [**[Contributions](https://claude.ai/chat/Contributions)**](Contributions) | Journal des contributions et répartition des tâches |

---

##  Équipe Projet

### Structure Organisationnelle

| Rôle | Membre(s) | Responsabilités |
|------|-----------|----------------|
| **Chef de Projet / Product Owner** | [Votre Nom] | Coordination générale, vision produit, relation client |
| **Scrum Master** | [Nom] | Facilitation cérémonies, résolution blocages |
| **Lead Frontend** | [Nom A], [Nom B] | Développement React, UI/UX, intégration APIs |
| **Lead Backend** | [Nom C] | API REST, base de données, architecture serveur |
| **DevOps Engineer** | [Nom D] | CI/CD, conteneurisation, infrastructure cloud |
| **QA Engineer** | [Nom] | Tests, qualité, validation fonctionnelle |

> **Note** : Remplacez les noms placeholders par les membres réels de votre équipe. Vous pouvez créer des pages de profil individuelles pour chaque membre si nécessaire.

### Répartition des Responsabilités

```
Chef de Projet
    ├── Équipe Développement
    │   ├── Frontend Team
    │   ├── Backend Team
    │   └── QA Team
    └── Équipe DevOps
        ├── Infrastructure
        └── CI/CD
```

---

##  Méthodologie Agile

### Framework Scrum

Ce projet suit la méthodologie **Scrum** avec les caractéristiques suivantes :

- **Durée des sprints** : 2 semaines
- **Nombre de sprints** : 4 sprints planifiés
- **Vélocité cible** : 30-35 story points par sprint
- **Incrément** : Fonctionnalités déployables à la fin de chaque sprint

### Cérémonies

| Cérémonie | Fréquence | Durée | Objectif |
|-----------|-----------|-------|----------|
| Daily Stand-up | Quotidien | 15 min | Synchronisation équipe |
| Sprint Planning | Début de sprint | 2 heures | Planification des tâches |
| Sprint Review | Fin de sprint | 1 heure | Démonstration au PO |
| Sprint Retrospective | Fin de sprint | 1 heure | Amélioration continue |
| Backlog Refinement | Mi-sprint | 1 heure | Clarification des stories |

---

## Outils et Ressources

### Gestion de Projet

| Outil | Usage | Lien |
|-------|-------|------|
| **GitHub Projects** | Kanban, gestion du backlog | [[Projects Board](https://github.com/its-abdou/slack-clone/projects)](https://github.com/its-abdou/slack-clone/projects) |
| **GitHub [Issues](https://github.com/its-abdou/slack-clone/issues)** | Tracking des tâches et bugs | [Issues](https://github.com/its-abdou/slack-clone/issues) |
| **GitHub [Wiki](https://github.com/its-abdou/slack-clone/wiki)** | Documentation (ce site) | [Wiki](https://github.com/its-abdou/slack-clone/wiki) |
| **GitHub [Actions](https://github.com/its-abdou/slack-clone/actions)** | Pipeline CI/CD | [Actions](https://github.com/its-abdou/slack-clone/actions) |

### Communication

- **Slack / Discord** : Communication quotidienne de l'équipe
- **Microsoft Teams** : Réunions vidéo et présentations
- **Email** : Communication formelle avec les encadrants

### Développement

- **Repository** : [https://github.com/its-abdou/slack-clone](https://github.com/its-abdou/slack-clone)
- **README principal** : [[README.md](https://github.com/its-abdou/slack-clone/blob/main/README.md)](https://github.com/its-abdou/slack-clone/blob/main/README.md)
- **Documentation API** : `/docs` dans le repository

---

##  Indicateurs Clés de Performance

| Métrique | Valeur Cible | Statut Actuel |
|----------|--------------|---------------|
| Vélocité moyenne | 30-35 pts/sprint | 32 pts ✅ |
| Taux de complétion | > 80% | 85% ✅ |
| Couverture de tests | > 70% | 70% ✅ |
| Bugs critiques ouverts | 0 | 0 ✅ |
| Temps de build CI | < 5 min | 3m 24s ✅ |

---

##  Démarrage Rapide

### Pour les Développeurs

1. **Cloner le repository**
   ```bash
   git clone https://github.com/its-abdou/slack-clone.git
   cd slack-clone
   ```

2. **Consulter le guide d'installation**
   - Voir la page [[Installation & Démarrage](https://claude.ai/chat/Installation)](Installation)

3. **Lire les conventions de code**
   - Convention de branches : feature/, bugfix/, hotfix/
   - Convention de commits : Conventional Commits
   - Process de Pull Request

### Pour les Évaluateurs

1. **Consulter la présentation** : [[Présentation](https://claude.ai/chat/Pr%C3%A9sentation)](Présentation)
2. **Explorer l'architecture** : [[Architecture](https://claude.ai/chat/Architecture)](Architecture)
3. **Examiner les user stories** : [[User Stories](https://claude.ai/chat/User-Stories)](User-Stories)
4. **Évaluer le bilan** : [[Bilan du Projet](https://claude.ai/chat/Bilan-Projet)](Bilan-Projet)

---

##  Contact et Support

### Équipe Projet
- **Email** : [votre.email@institution.fr]
- **Repository Issues** : [[Ouvrir une issue](https://github.com/its-abdou/slack-clone/issues/new)](https://github.com/its-abdou/slack-clone/issues/new)

### Encadrement Académique
- **Encadrant** : [Nom de l'encadrant]
- **Institution** : [Nom de l'institution]
- **Année Académique** : 2024-2025

---

##  Notes Importantes

> **Documentation vivante** : Cette documentation est maintenue à jour tout au long du projet. Consultez régulièrement pour les dernières informations.

> **[Contributions](https://claude.ai/chat/Contributions)** : Pour contribuer à cette documentation, consultez la page [Contributions](Contributions) ou ouvrez une Pull Request.

> **Versions** : 
> - Version actuelle : 1.0
> - Dernière mise à jour : [Date]
> - Prochain release : [Date si applicable]

---

**Licence** : Ce projet est développé dans un cadre académique.

**Copyright** © 2024-2025 | Équipe Slack Clone | [ENPO PRIME]