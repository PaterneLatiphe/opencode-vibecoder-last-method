# Méthode équipe senior pour OpenCode

Ce dépôt propose une méthode de travail à utiliser avec OpenCode pour organiser la revue de code et la délégation à des agents IA.

Il contient deux éléments principaux : `SKILL.md`, qui décrit la méthode, et le dossier `agents/`, qui regroupe 17 définitions d'agents génériques. Ce sont des instructions destinées à guider le travail ; ce dépôt ne fournit pas de logiciel ou de bibliothèque exécutable.

## Principes de la méthode

- Consulter les rôles spécialisés lorsque leur intervention peut réellement aider.
- Définir le travail attendu avant de déléguer une tâche.
- Vérifier les affirmations à partir des fichiers et des commandes réellement exécutés.
- Documenter les décisions techniques importantes.
- Relire les résultats des agents avant de les intégrer.
- Garder une trace des vérifications et des points qui restent à traiter.

La méthode prévoit aussi des règles pour les plans de travail, les audits, les benchmarks, la sécurité des informations et les contributions.

## Installation

Pour rendre le skill disponible dans un seul projet, copie `SKILL.md` dans :

```text
.opencode/skills/methode-equipe-senior/
```

Pour l'utiliser dans plusieurs projets, installe-le dans :

```text
~/.config/opencode/skills/methode-equipe-senior/
```

Le dossier `agents/` peut être copié dans `.opencode/agents/` pour un projet ou dans `~/.config/opencode/agents/` pour une installation globale.

Adapte les rôles et les règles à ton équipe : les agents fournis sont des points de départ, pas une configuration obligatoire.

## Quand l'utiliser

Cette méthode est surtout utile avant une modification importante, une décision d'architecture, une délégation à un agent ou une revue de code. Elle n'a pas vocation à imposer une procédure complète pour chaque petite question.

## Licence

MIT. La licence permet l'utilisation, la modification et la redistribution du contenu, sous réserve de conserver les mentions requises.

## Mots-clés

OpenCode, agents IA, revue de code, délégation, méthode de développement, workflow agentique, AI coding agents, code review, software engineering, developer workflow, agentes de IA, engenharia de software.