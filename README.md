# Méthode équipe senior pour OpenCode

`methode-equipe-senior` est une méthode de travail pour OpenCode : elle cadre la revue de code et la délégation à des agents IA avant toute écriture, vérification ou décision structurante.

## Ce que ce dépôt apporte

Une seule pièce méthodologique : `SKILL.md`. Ce n'est ni un outil, ni un script, ni une bibliothèque : c'est un jeu d'instructions que tu charges dans OpenCode et qui te rappelle quoi faire avant d'agir.

La méthode repose sur trois réflexes : consulter les agents du domaine avant d'écrire, prouver chaque affirmation sur des fichiers ou des commandes, laisser une trace réutilisable. Les invariants et les règles métier restent ceux de ton projet ; le skill fournit la méthode, pas le fond.

## Les 11 sections

| Section | Ce qu'elle règle |
|---|---|
| 1. Règle d'or | Aucun code sans consultation des agents du domaine ; contrôle avant et après ; absence d'un agent justifiée par écrit. |
| 2. Table de routage | Un domaine touché correspond à des agents nommés ; adapte les identifiants à ton équipe. |
| 3. Chaque senior dirige une équipe | Sous-agents, synthèse des rapports, arbitrage des désaccords, profondeur limitée, cycles interdits. |
| 4. Délégation et contrats de sortie | Contrat écrit avant le lancement, permission vérifiée, rapport relu sur les fichiers réels. |
| 5. Invariants | Une source canonique unique, référencée par libellé, jamais recopiée dans les prompts. |
| 6. Vérification | Périmètre, commande canonique, sortie consignée, artefacts rouverts, verdict `passe` / `échec` / `non exécutable`. |
| 7. Décisions structurantes (ADR) | ADR écrit avant l'implémentation, relu, avec statut, critère vérifiable et preuve datée. |
| 8. Textes destinés à l'utilisateur | Français, tutoiement, distinction entre `Vérifié`, `Suggestion` et `Hypothèse`, markdown sobre. |
| 9. Amélioration continue | Playbook persistant, entrée datée après chaque mission, documentation officielle citée si une pratique peut être périmée. |
| 10. Définition de terminée | Retours appliqués ou écartés avec raison, vérifications consignées, agents intervenus et absences annoncés. |
| 11. Publier sans fuite | Aucun chemin absolu, nom, jeton ni configuration locale dans un artifact public. |

## Installation

1. Copie `SKILL.md` dans `.opencode/skills/methode-equipe-senior/` à la racine de ton projet.
2. Pour tous tes projets, copie-le plutôt dans `~/.config/opencode/skills/methode-equipe-senior/`.
3. Les skills sont découverts automatiquement ; recharge la session en cours seulement si elle ne les voit pas.
4. Invoque-le en écrivant `@methode-equipe-senior` dans ton prompt.

OpenCode le propose aussi automatiquement quand la tâche correspond à sa description. Le dossier donne l'identifiant du skill : garde-le en kebab-case. En cas d'identifiant identique, la version du projet prend le pas sur la version globale, sauf entrée explicite `skills` dans la configuration.

## Utilisation typique

- Avant d'écrire ou modifier du code, un test, une documentation ou une procédure.
- Avant de déléguer à un agent ou de relire un livrable.
- Avant une décision structurante : architecture, schéma, stockage, dépendance, changement de paradigme.
- Pas besoin de le charger pour une question factuelle sans écriture ni décision.

## Ce que le skill ne fait pas

- Il ne remplace pas tes règles métier ni tes invariants : il s'y réfère et te demande de les lire.
- Il n'exécute aucune vérification à ta place : il fixe comment la conduire et quoi consigner comme preuve.
- Il ne nomme pas tes agents : il donne la forme d'une équipe, à toi de choisir les rôles.
- Il ne valide pas le travail d'un subagent : c'est toi qui relis les fichiers et les URLs.

## Mots-clés

OpenCode, agents IA, méthode de travail, revue de code, délégation, ADR, playbook, décision technique, documentation, ingénierie logicielle, productivité développeur, vérification, AI agents, agentic workflow, code review, technical decision, software engineering, developer productivity, skill, delegation, procedure, architecture decision record

## Licence

MIT. Tu peux utiliser, modifier et redistribuer ce skill à condition de conserver l'avis de licence.
