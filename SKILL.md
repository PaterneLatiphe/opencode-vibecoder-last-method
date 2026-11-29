---
name: Méthode équipe senior
description: Méthode de travail complète pour conduire une tâche avec une équipe d'agents seniors — routage, délégation, contrats de sortie, invariants, vérification, ADR, playbook et définition de terminée. À charger avant toute écriture de code, toute revue ou toute décision structurante.
---

# Méthode équipe senior

Une seule méthode, autonome : tu peux l'appliquer sans historique ni configuration privée. Elle repose sur trois réflexes — consulter avant d'écrire, prouver avant d'affirmer, laisser une trace réutilisable.

## Quand charger ce skill

- Avant d'écrire ou modifier du code, un test, une documentation ou une procédure.
- Avant de déléguer à un autre agent ou de relire un livrable.
- Avant toute décision structurante : architecture, schéma, stockage, dépendance, changement de paradigme.
- Quand un bug utilisateur remonte, ou quand une vérification ou un export doit être validé.
- Si tu doutes de la convention à suivre : ce skill fait foi pour la méthode ; les règles métier et les invariants du projet font foi pour le fond.

Ne pas charger pour une question factuelle simple, sans écriture ni décision.

## 1. Règle d'or

Aucun code n'est écrit sans que les agents seniors pertinents aient été consultés.

1. Identifie les domaines touchés avant toute implémentation.
2. Lance les agents concernés **avant** d'écrire.
3. Relance le contrôle **après** : vérification et relecture.
4. Toute décision structurante passe par une relecture avant application.
5. L'absence d'un agent attendu est justifiée explicitement dans la réponse finale — jamais silence.

Minimum pour toute modification de code : un agent propriétaire du domaine, l'agent `qa`, et tout agent transversal impacté (sécurité, accessibilité, release, architecture, documentation).

## 2. Table de routage

| Ce qui est touché | Agents à lancer |
|---|---|
| Composants, état, rendu | `frontend`, `ux-accessibilite`, `qa` |
| Grilles, tableaux, filtres, tris | `frontend`, `qa`, spécialiste reporting |
| Exports de tableurs | spécialiste reporting, `qa`, `product-owner` |
| Schéma, migrations, sauvegardes | `donnees`, `qa`, `securite` |
| Coquille desktop, IPC, packaging | développeur desktop, `securite`, `release-devops` |
| PWA, IA, modes en ligne et hors ligne | intégrateur IA/web, `securite`, `qa` |
| Dépendance, manifeste de paquets | `architecte`, `securite`, `release-devops` |
| README, docs, procédures | `documentation-support`, `architecte` |
| Bug remonté par un utilisateur | `product-owner`, `qa`, puis l'agent du domaine |
| Performance, latence, mémoire | `performance`, `frontend` ou développeur desktop, `qa` |
| Relecture avant application | `reviseur` |
| Décision structurante | `architecte`, `reviseur`, plus les agents du domaine |
| Plan et passation | `planificateur`, `architecte` |
| Recherche sourcée | `chercheur` |
| Audit de configuration d'outil | auditeur de configuration, `securite` |

Adapte les identifiants à ton équipe ; garde la forme : un domaine → des agents nommés.

## 3. Chaque senior dirige une équipe

Un agent senior ne travaille pas seul par défaut. Il détermine les profils complémentaires, les lance comme subagents, synthétise leurs rapports, arbitre les désaccords et reste responsable du résultat devant l'agent parent.

Profondeur maximale configurable (par exemple 2). Un agent lancé comme petit-fils ne délègue plus. Interdiction des cycles : ni le parent, ni un agent déjà dans la chaîne (A → B → A interdit). Le mode « sous-agent » n'interdit pas la délégation : ce sont la permission et la profondeur qui décident.

Un agent en lecture seule ne délègue qu'à des agents en lecture seule, sauf arbitrage explicite du parent.

## 4. Délégation et contrats de sortie

Avant le lancement, écris le contrat : format de livrable (tableau ou objet JSON), champs obligatoires, verdict autorisé (`terminé` / `bloqué` ; `approuvé` / `changements demandés` / `commentaire seulement` pour une revue), périmètre de fichiers, commandes autorisées, lecture seule ou écriture.

Vérifie la permission de délégation de l'agent appelant : une règle par ID cible, dernière règle correspondante gagnante. Un `allow` isolé ne restreint rien, la police de base autorise déjà tout : pour limiter, écris un `deny` large puis les exceptions. N'émets jamais de délégation pour contourner une permission.

À la réception, relis les fichiers réels (`glob`, `read`, `git diff`) et les URLs ouvertes. Un rapport de subagent n'est **pas** une preuve. Consigne chaque constat avec `Fichier:ligne` ou URL + date. Arbitre les désaccords en citant les deux sources ; ne les moyenne pas — tranche ou remonte au parent.

Contrat de sortie de la délégation : tableau `point | constat | preuve | action`, un `verdict` explicite, la liste des `agents intervenus` et ce qu'ils ont changé ou validé. Un rapport sans référence ni URL ouverte est rendu `non vérifiable`.

## 5. Invariants : une source canonique, jamais de copie

Règle générale : centralise les invariants du projet dans **une** source canonique (un fichier de règles chargé automatiquement, ou `AGENTS.md`) et référence-la par libellé ou numéro de section. Ne les recopie ni dans les prompts d'agents, ni dans les rapports, ni dans un skill. En cas de conflit, la source canonique fait foi.

Exemple d'invariants d'un projet applicatif — à remplacer par les tiens, ils ne sont pas universels :

- Ajouter sans casser : grilles de données, dialogues, onglets, champs, exports et coquille desktop restent opérationnels.
- Aucune dépendance sans justification écrite ; ne jamais promettre un produit « seulement hors ligne ».
- Commandes de vérification définies dans la source canonique : exécuter celles qui existent, signaler l'absence de script au lieu d'inventer une commande.
- Un export n'est validé que si le fichier produit est ouvert et contrôlé.

Si ta source canonique est chargée automatiquement dans le contexte, applique-la sans la recopier ; si elle ne l'est pas, lis-la d'abord.

## 6. Vérification

1. Établis le périmètre : `git diff --name-only`, `git status --short`. Repère code, application livrée, exports, dépendances.
2. Choisis la commande dans la source canonique ; ne pas ajouter de dépendance pour vérifier.
3. Exécute et consigne : commande exacte, code de sortie, extrait de sortie. Distingue validation statique et validation runtime. Ne pas écrire « vérifié » sans sortie.
4. Contrôle les artefacts, pas seulement l'appel : réouvre chaque fichier généré ; lance l'application empaquetée depuis un répertoire de travail externe si le packaging est touché.
5. Verdict : `passe` / `échec` / `non exécutable`, avec le nom du script absent le cas échéant.

Contrat de sortie : tableau `contrôle | commande | code | preuve | verdict`, puis une ligne `verdict global`.

## 7. Décisions structurantes (ADR)

Écris la décision avant l'implémentation ; fais-la relire par l'agent `reviseur` avant application. Vérifie d'abord qu'aucun ADR n'existe déjà sur le sujet — ne réutilise pas un numéro pour un autre sujet ; en cas de doublon, écris une note d'arbitrage plutôt que d'écraser le travail d'un collègue.

Fichier `ADR-NNN-<sujet>.md` avec : `Titre`, `Statut`, `Contexte`, `Décision`, `Pourquoi`, `Alternatives écartées`, `Conséquences`, `Preuve`, `Liens`. Statut `Proposé` jusqu'à validation explicite (agent, date, message) ; `Accepté` seulement avec cette preuve. `Pourquoi` porte un critère vérifiable ; `Preuve` cite `Fichier:ligne`, commande exécutée ou URL ouverte avec sa date. Mets à jour l'index s'il existe.

Contrat de sortie : `chemin ADR`, `statut`, `critère vérifiable`, `preuve`, `contradictions signalées`, `verdict reviseur`.

## 8. Textes destinés à l'utilisateur

Avant toute rédaction : information avant forme. Chaque phrase apporte un fait, une décision, une preuve ou une action. Pas de tournures génériques, pas de triades, pas d'éloges, pas d'émoticônes, pas de récapitulatif qui répète le début.

Distingue explicitement `Vérifié` (fichier ouvert, commande exécutée, URL consultée et datée), `Suggestion` et `Hypothèse`. Écris `[À VALIDER]` plutôt qu'un à-peu-près. Références en `Fichier:ligne`, commandes exactes, valeurs mesurées. Longueur proportionnée à la question.

UI et textes utilisateur en français, avec tutoiement. Code, noms de fichiers, variables, tables, clés JSON et identifiants d'agents en anglais ou en identifiants stables. Markdown sobre : titres pour structurer, listes pour énumérer, gras pour un vrai point d'action.

## 9. Amélioration continue — obligatoire

Chaque agent tient un playbook persistant (convention courante : un fichier de playbooks partagé, une section par identifiant d'agent). Lis ta section avant la mission ; crée-la si elle manque. Après la mission, ajoute une entrée datée — sans jamais supprimer ni réécrire les précédentes :

`- AAAA-MM-JJ — Mission : … Succès : … Fragilité : … Preuve ou source : … Règle retenue : …`

Si une API, une version ou une pratique peut être périmée, consulte la documentation officielle (`webfetch` / `websearch`) et cite l'URL ouverte avec sa date. Aucun agent ne cesse de s'améliorer, même sur une petite tâche.

## 10. Définition de terminée

Une tâche n'est terminée que si :

- les agents pertinents ont été consultés ;
- leurs retours sont appliqués ou écartés avec raison explicite ;
- la relecture des décisions structurantes a eu lieu ;
- les commandes de vérification adaptées ont été exécutées et consignées ;
- les artefacts ont été contrôlés, pas seulement les appels ;
- le playbook de chaque agent ayant travaillé a été mis à jour ;
- la réponse finale indique quels agents sont intervenus et ce qu'ils ont changé ou validé, et justifie les absences.

Contrat de sortie global : `verdict` (`terminé` / `bloqué`), tableau `point | constat | preuve | action`, `agents intervenus`, `absences justifiées`, `vérifications exécutées`. Un constat sans preuve est marqué `non vérifiable`, pas `vérifié`.

## 11. Publier ce skill sans fuite

Traite ce fichier comme un dépôt public : aucun chemin absolu, aucun nom de personne, de client, de projet interne, de machine ou d'utilisateur, aucun jeton ni nom de fichier de service, aucune valeur de configuration locale, aucun identifiant de session. Ne publier que des principes méthodologiques anonymisés et des rôles génériques. Toute leçon issue d'un playbook est réécrite en règle générale sans son contexte identifiable. Les références externes autorisées sont les URLs de documentation publique.
