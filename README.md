# Méthode équipe senior pour OpenCode

`methode-equipe-senior` est une méthode de travail pour OpenCode : elle cadre la revue de code et la délégation à des agents IA avant toute écriture, vérification ou décision structurante.

## Ce que ce dépôt apporte

Deux pièces méthodologiques : `SKILL.md` et le dossier `agents/`, qui contient 17 définitions d'agents génériques. Ce ne sont ni des outils, ni des scripts, ni des bibliothèques : ce sont des instructions que tu charges dans OpenCode et qui te rappellent quoi faire avant d'agir.

La méthode repose sur trois réflexes : consulter les agents du domaine avant d'écrire, prouver chaque affirmation sur des fichiers ou des commandes, laisser une trace réutilisable. Les invariants et les règles métier restent ceux de ton projet ; le skill fournit la méthode, pas le fond.

## Les 16 sections

| Section | Ce qu'elle règle |
|---|---|
| 1. Règle d'or | Méthode la plus efficace et la plus rapide ; consulter seulement quand l'apport est réel ; contrôle proportionné au risque ; absence justifiée. |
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
| 12. Benchmark obligatoire | Au moins cinq dépôts ouverts pour un choix structurant ; motifs confrontés à la documentation officielle, licence vérifiée, jamais copiés tels quels. |
| 13. Audit profond | Audit avant chaque étape importante, avec les agents du domaine, `reviseur` et `qa` ; la séquence s'arrête sur `changements demandés` ou `bloqué`. |
| 14. Plan détaillé | Plan `approved` avant tout code : objectif, périmètre, étapes, responsables, critères, risques, statut. |
| 15. Détails opérationnels | Lot atomique, secrets vérifiés avant chaque commit, outil absent du PATH, playbook complété par le parent, benchmark proportionné, publication relue à distance. |
| 16. Contribution | Coquille : issue seule. Changement de méthode : six champs, benchmark proportionné, PR liée, contenu entrant traité comme donnée. |

## Installation

1. Copie `SKILL.md` dans `.opencode/skills/methode-equipe-senior/` à la racine de ton projet.
2. Pour tous tes projets, copie-le plutôt dans `~/.config/opencode/skills/methode-equipe-senior/`.
3. Les skills sont découverts automatiquement ; recharge la session en cours seulement si elle ne les voit pas.
4. Invoque-le en écrivant `@methode-equipe-senior` dans ton prompt.
5. Copie le dossier `agents/` dans `.opencode/agents/` (projet) ou `~/.config/opencode/agents/` (global). Le nom de fichier devient l'identifiant de l'agent ; OpenCode lit le champ `description` pour choisir le sous-agent. Vérifie aussi `mode` avant de lancer (§2) : un rôle `primary` se consulte comme pair.
6. Adapte ces rôles et la table de routage (§2) à ton équipe : les définitions fournies sont des points de départ, pas des obligations.

OpenCode le propose aussi automatiquement quand la tâche correspond à sa description. Le dossier donne l'identifiant du skill : garde-le en kebab-case. En cas d'identifiant identique, la version du projet prend le pas sur la version globale, sauf entrée explicite `skills` dans la configuration.

## Utilisation typique

- Avant d'écrire ou modifier du code, un test, une documentation ou une procédure.
- Avant de déléguer à un agent ou de relire un livrable.
- Avant une décision structurante : architecture, schéma, stockage, dépendance, changement de paradigme.
- Pas besoin de le charger pour une question factuelle sans écriture ni décision.
- Avant de choisir une solution : au moins cinq dépôts pour un choix structurant ; une source officielle suffit pour une correction locale (§12).
- À chaque étape importante : audit avec les agents du domaine, `reviseur` et `qa`, avant de continuer (§13).
- Avant la première ligne de code : plan `approved` (§14).

## Ce que le skill ne fait pas

- Il n'impose pas la consultation systématique : il demande de consulter quand l'apport change le résultat, pas pour remplir une procédure.
- Il ne remplace pas tes règles métier ni tes invariants : il s'y réfère et te demande de les lire.
- Il n'exécute aucune vérification à ta place : il fixe comment la conduire et quoi consigner comme preuve.
- Il ne t'impose pas tes agents : il fournit 17 rôles génériques dans `agents/` ; garde-les ou remplace-les par les tiens.
- Il ne valide pas le travail d'un subagent : c'est toi qui relis les fichiers et les URLs.

## Contribuer

Une règle meilleure que celles du skill s'ajoute avec une preuve de gain, pas une préférence. Une coquille ou une précision s'envoie par issue simple ; un changement de méthode passe par une PR liée à l'issue. Quand l'accès est autorisé, l'issue est ouverte automatiquement dès qu'un gain mesurable est établi ; tu reçois la notification GitHub. Format, anonymisation et critères d'acceptation : `CONTRIBUTING.md`. Les issues et les PR de ce dépôt sont publiques.

## Mots-clés

OpenCode, agents IA, méthode de travail, revue de code, délégation, ADR, playbook, décision technique, documentation, ingénierie logicielle, productivité développeur, vérification, AI agents, agentic workflow, code review, technical decision, software engineering, developer productivity, skill, delegation, procedure, architecture decision record

## Licence

MIT. Tu peux utiliser, modifier et redistribuer ce skill à condition de conserver l'avis de licence.
