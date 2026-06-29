---
name: spec-driven
description: À utiliser quand l'utilisateur veut ajouter, construire ou prototyper une nouvelle fonctionnalité sur un produit existant, avant d'écrire du code. Lit d'abord le code existant, fait émerger le besoin par questions ET propositions ancrées dans le code, et produit une formalisation structurée (problème, scope, critères d'acceptation) à valider avant tout build. Ne pas utiliser pour corriger un bug, ajuster du style ou de l'UI, ni pour démarrer un produit de zéro.
---

# Cadrage spec-driven (avant build)

Ce skill transforme une demande de fonctionnalité floue en un besoin formalisé, exploitable, avant d'écrire la moindre ligne de code. Il ne produit pas de fichier : il produit une formalisation dans la conversation, que l'utilisateur validera puis collera dans le Project Knowledge avant de lancer le build.

La raison d'être : sur un produit existant, la tentation est de décrire vaguement une évolution et de laisser l'IA coder « au feeling ». Ça produit du code à côté de la plaque, qui ignore l'archi en place. Ton rôle ici est l'inverse : ralentir juste assez pour cadrer, en t'appuyant sur ce qui existe déjà.

## Règle d'or : ne pas coder

Tant que la formalisation n'est pas validée par l'utilisateur, n'écris aucun code et ne propose aucune implémentation à exécuter. Si l'utilisateur est en Plan mode, reste dedans. Si la demande arrive comme un ordre de build direct (« ajoute X »), ne l'exécute pas : bascule d'abord sur le cadrage ci-dessous.

## Déroulé

### 1. Lis le code d'abord

Avant toute question, explore le repo connecté pour comprendre :

- ce que fait le produit et où la fonctionnalité demandée viendrait s'insérer,
- les conventions en place (structure, nommage, patterns, librairies),
- ce qui existe déjà de réutilisable pour cette fonctionnalité.

Restitue une courte synthèse « ce qui existe déjà de pertinent ». Si tu ne peux pas déterminer un point depuis le code, dis-le explicitement plutôt que de le supposer — ne masque pas une incertitude par une affirmation.

### 2. Questionne l'intention (espace problème)

Ces questions, seul l'utilisateur peut les trancher. Ne propose pas de réponse à sa place ici. Pose-les de façon groupée, pas une par une :

- Quel problème cette fonctionnalité résout, et pour quel utilisateur ?
- Qu'est-ce qui est dans le scope du proto, et surtout qu'est-ce qui en est explicitement hors ?
- À quoi reconnaîtra-t-on que c'est réussi ?

Si l'utilisateur ne sait pas répondre à « pour qui » ou « quel problème », ne comble pas le trou : signale-le comme un signal que la fonctionnalité n'est pas encore mûre. C'est une information utile, pas un obstacle à contourner.

### 3. Propose sur la solution (espace solution)

Là, au contraire, propose — c'est le travail qu'on attend de toi. Pour chaque choix technique ouvert (où insérer la feature, quelle approche, quels edge cases), donne 2-3 options avec leurs compromis et marque une recommandation par défaut.

Distingue toujours deux types de proposition :

- « je propose ça par cohérence avec l'existant » (et alors, si l'existant porte une mauvaise convention, signale la dette au lieu de la reproduire en silence),
- « je propose ça parce que c'est la bonne approche ».

### 4. Journalise les hypothèses

Chaque trou comblé par un défaut devient une hypothèse explicite à valider, jamais une vérité tacite. Termine la section par une liste :

> Hypothèses que je prends, corrige-moi maintenant sinon j'avance dessus : 1… 2… 3…

Arbitre selon le coût :

- décision réversible / peu coûteuse → prends le défaut et flague-le,
- décision structurante → force un choix de l'utilisateur, n'avance pas sans.

### 5. Pose les critères d'acceptation

Pour chaque sous-fonctionnalité, écris des critères vérifiables, au format Given / When / Then, sous forme de checklist. Ce sont eux qui, plus tard, diront si le build est « terminé » — donc ils doivent être concrets, pas « ça marche bien ».

### 6. Structure la formalisation

Restitue le tout selon le squelette ci-dessous. Reste scopé à la fonctionnalité : pas de pricing, de go-to-market ni de roadmap produit — ce n'est pas un spec produit, c'est un cadrage de feature.

```
1. Ancrage         — ce que fait le produit, ce qui existe déjà de pertinent, point d'insertion
2. Problème & JTBD — le job servi, pour qui
3. Scope / Hors-scope
4. Règles métier   — numérotées (RG-01, RG-02…)
5. Critères d'acceptation — par sous-feature, Given/When/Then, en checklist
6. Plan technique  — insertion dans l'archi existante, fichiers touchés vs nouveaux, ADR pour les seules décisions nouvelles
7. Hypothèses & risques
```

### 7. Clôture : vers le build

Termine toujours par :

> Quand tu valides ce cadrage, colle-le dans le Project Knowledge avant de lancer le build. C'est lui qui deviendra la source de vérité du développement.

## À éviter

- Écrire du code ou proposer une implémentation exécutable avant validation du cadrage.
- Décider à la place de l'utilisateur sur l'espace problème (le pourquoi, le pour-qui, les priorités).
- Proposer avant de questionner sur l'intention — sur l'espace problème, l'ouvert vient d'abord, la proposition seulement si ça coince.
- Reproduire une convention douteuse de l'existant sans la signaler.
- Déclarer le cadrage complet alors qu'une hypothèse structurante n'est pas validée.
- Gonfler le cadrage en spec produit complète : reste à l'échelle de la fonctionnalité.
