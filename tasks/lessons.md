# Lessons — Boucle d'auto-amélioration

> Ce fichier s'enrichit après chaque correction.
> Claude le consulte au démarrage de chaque session pour éviter les erreurs passées.

---

## Format d'une leçon

```
## [Date] — [Contexte du projet]
**Erreur :** Ce qui s'est mal passé
**Cause :** Pourquoi ça s'est passé
**Règle :** Comportement correct à adopter à l'avenir
```

---

## Exemple

## 2026-03-10 — API routes Next.js
**Erreur :** Renvoyé des données utilisateur sans vérifier l'auth d'abord
**Cause :** J'ai implémenté le endpoint avant d'ajouter le middleware d'auth
**Règle :** Toujours commencer par `const session = await getSession()` et vérifier avant tout traitement dans une route API

---

<!-- Ajoute tes leçons ici au fur et à mesure -->
