# Journal IA

Règle d'or : je dois pouvoir expliquer chaque ligne que je commite.
Une entrée par usage en zone orange (et par usage notable en zone verte).

| Date | TP | Outil | Prompt (résumé) | Gardé | Modifié ou rejeté, et pourquoi | Vérifié par |
|---|---|---|---|---|---|---|
| 2026-12-20 | TP1 | Gemini | « Explique les étapes d'installation du poste, de l'environnement virtuel et des commandes Git du TP1 » | Les explications des commandes et des erreurs PowerShell/pip | Adapté le README pour un travail individuel | Exécution locale (`pytest`, `ruff`, `git status`) |
| 2026-12-21 | TP2 | Gemini | « Accompagnement sur Client, Panier et audit d'une modélisation produits/paiements » | Explications des concepts (encapsulation, Decimal, table de transitions) et structure des classes | Rejeté dans l'audit les défauts classiques (prix en `float`, classe `GestionnaireBoutique` fourre-tout, `if isinstance(...)`, héritage trop profond) au profit de classes simples et encapsulées | 52 tests `pytest` verts, `ruff check` et `ruff format` |