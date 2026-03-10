# Claude Code Playbook
### Passe de "copilote basique" à "workflow de dev autonome" en une session

---

> **Ce guide est basé sur les best practices officielles publiées par Boris Cherny**,
> le créateur de Claude Code chez Anthropic — issues du repo `anthropics/claude-code`,
> de la documentation officielle, et des patterns validés par la communauté sur X et GitHub.
>
> **Fichiers prêts à copier** → [github.com/RonaldPrecieux/claude-code-playbook](https://github.com/RonaldPrecieux/claude-code-playbook)

---

## Avant de commencer — Le problème

Tu as installé Claude Code. Tu lui poses des questions, il répond. C'est utile.

Mais à chaque nouvelle session, tu recommences à zéro :
- Tu réexpliques ton projet
- Tu répètes tes conventions de code
- Tu re-précises comment tu veux qu'il travaille
- Et quand il fait une erreur, il la refera demain

**Claude Code n'a pas de mémoire entre les sessions par défaut.**

Ce guide te montre comment construire un système où Claude connaît ton projet, respecte tes règles, et s'améliore après chaque correction — session après session.

Les trois outils pour ça :
1. **`CLAUDE.md`** — la mémoire permanente de ton projet
2. **Les sous-agents** — des instances Claude spécialisées pour des tâches précises
3. **`tasks/`** — un système de gestion de tâches + apprentissage

---

## Partie 1 — CLAUDE.md : la mémoire de ton projet

### C'est quoi

`CLAUDE.md` est un fichier Markdown que Claude lit **automatiquement au démarrage de chaque session**.

C'est le briefing que tu écrirais pour un dev freelance qui rejoint ton projet aujourd'hui — avec zéro contexte. Tu lui expliques la stack, les commandes, les conventions, les points critiques. Sauf que ce dev relit ce briefing à chaque fois qu'il ouvre son laptop.

### Où le mettre

```
ton-projet/
└── CLAUDE.md        ← ici. C'est tout.
```

Pour les utilisateurs avancés, il existe une hiérarchie :

| Emplacement | Portée |
|---|---|
| `~/.claude/CLAUDE.md` | S'applique à **tous** tes projets |
| `./CLAUDE.md` | Ce projet uniquement (partagé via git) |
| `src/auth/CLAUDE.md` | Chargé uniquement quand Claude touche des fichiers dans ce dossier |

**Pour débuter** : un seul `CLAUDE.md` à la racine de ton projet, c'est suffisant.

---

### Ce qu'il faut mettre dedans

**Règle d'or (Boris Cherny, Anthropic) :**

> *"Pour chaque ligne, demande-toi : est-ce que la supprimer ferait faire des erreurs à Claude ? Si non, supprime-la."*

Voici ce qui appartient dans un `CLAUDE.md` efficace :

| Inclure | Exclure |
|---|---|
| Commandes build/test que Claude ne peut pas deviner | Ce que Claude peut lire dans ton code |
| Conventions spécifiques à **ton** projet | Conventions standard du langage |
| Décisions d'architecture importantes | Documentation API détaillée (mets un lien) |
| Variables d'environnement requises | "Écris du code propre" — il sait déjà |
| Comportements non-évidents et gotchas | Tout ce qui change souvent |

**Taille cible : 50 à 80 lignes.** Au-delà de 200 lignes, l'adhérence baisse.

---

### Structure section par section

Voici les sections qui composent un `CLAUDE.md` efficace, expliquées une par une.

---

**Section 1 — Le projet (2 lignes max)**

```markdown
# MonProjet
SaaS de gestion de factures pour freelances. Stack Next.js + PostgreSQL + Stripe.
```

Une phrase. Ce que ça fait, pour qui. Claude s'en sert pour orienter ses réponses.

---

**Section 2 — Stack**

```markdown
## Stack
- Frontend : Next.js 16, TypeScript, Tailwind
- Backend : API Routes Next.js
- Base de données : PostgreSQL via Prisma
- Auth : Better-Auth
- Paiements : Stripe
- Hébergement : Vercel
```

Claude utilise ça pour inférer : quels imports utiliser, quelle syntaxe, quels patterns.

---

**Section 3 — Commandes**

```markdown
## Commandes
- Dev : `npm run dev`
- Build : `npm run build`
- Test ciblé : `npm test -- -t "NomDuTest"` ← préférer ça au lieu de toute la suite
- Lint : `npm run lint`
- Types : `npx tsc --noEmit`
```

Le test ciblé est important : lancer toute la suite de tests à chaque vérification est lent. Claude doit savoir comment lancer un seul test.

---

**Section 4 — Architecture**

```markdown
## Architecture
- `src/app/` → routes Next.js (App Router)
- `src/lib/db.ts` → client Prisma (singleton, toujours importer depuis là)
- `src/app/api/` → routes API, format `/api/[ressource]/route.ts`
- `prisma/schema.prisma` → schéma BDD
```

Donne les chemins clés. Claude n'a pas à explorer tout le repo pour trouver le client Prisma.

---

**Section 5 — Style de code**

```markdown
## Style de code
- TypeScript strict — pas de `any`
- ES Modules uniquement — pas de CommonJS (`require`)
- Commits conventionnels : `feat:`, `fix:`, `chore:`, `docs:`
- Branches : `feat/nom`, `fix/description`
```

Seulement les règles qui **diffèrent** des defaults. Pas "indente avec 2 espaces" — il le sait.

---

**Section 6 — IMPORTANT**

```markdown
## IMPORTANT
- IMPORTANT : Ne jamais exposer DATABASE_URL ou les clés Stripe côté client
- IMPORTANT : Toujours utiliser le client depuis `src/lib/db.ts`, pas d'instanciation directe
- IMPORTANT : Vérifier l'auth avant tout traitement dans les routes API
```

Le mot `IMPORTANT :` augmente l'attention de Claude sur ces lignes.
Réserve cette section aux règles critiques — celles dont la violation casse quelque chose.

---

**Section 7 — Workflow autonome**

```markdown
## Workflow
1. Écrire le plan dans `tasks/todo.md` avant tout code
2. Marquer les items au fur et à mesure
3. Ne jamais déclarer "fait" sans preuve que ça marche
4. Après une correction : mettre à jour `tasks/lessons.md`
```

C'est ici que tu instilles le comportement autonome. On y revient dans la Partie 3.

---

### Le template complet

Copie ce fichier dans ton projet depuis le repo GitHub :
**→ [CLAUDE.md](https://github.com/RonaldPrecieux/claude-code-playbook/blob/main/CLAUDE.md)**

Adapte chaque section à ton projet. 15 minutes de travail, des semaines de contexte économisé.

---

## Partie 2 — Les sous-agents : Claude en mode spécialisé

### C'est quoi

Un sous-agent = une instance Claude avec ses propres instructions, ses propres outils autorisés, et son propre modèle — encapsulés dans un fichier `.md`.

**Pourquoi ça change tout :**

Sans sous-agents, tu as une seule instance Claude qui fait tout. Elle explore, elle code, elle review, elle commit — dans le même contexte. Le contexte se remplit, les instructions se mélangent, la qualité baisse.

Avec des sous-agents, chaque rôle a sa propre instance :
- L'**explorateur** cherche dans le code sans polluer le contexte principal
- Le **reviewer** relit le code avec un regard neuf (il n'a pas écrit le code, il juge objectivement)
- Le **bug-fixer** se concentre sur un seul problème, avec les outils pour le régler

### Où les mettre

```
ton-projet/
└── .claude/
    └── agents/
        ├── code-reviewer.md
        ├── explorer.md
        └── bug-fixer.md
```

Ou dans `~/.claude/agents/` pour les avoir disponibles dans tous tes projets.

### Format d'un fichier sous-agent

```markdown
---
name: code-reviewer
description: Review le code modifié. Utiliser après chaque changement.
tools: Read, Grep, Glob
model: opus
permissionMode: default
maxTurns: 15
---

Instructions du sous-agent ici.
Tu es un dev senior. Tu analyses ce code...
```

**Les champs du frontmatter :**

| Champ | Ce que ça fait |
|---|---|
| `name` | Identifiant (lettres minuscules + tirets) |
| `description` | Phrase que Claude lit pour décider quand l'invoquer |
| `tools` | Outils autorisés — ce qu'il NE peut PAS faire, il ne le fait pas |
| `model` | `haiku` (rapide/cheap), `sonnet` (équilibré), `opus` (meilleur raisonnement) |
| `permissionMode` | `default` = demande confirmation, `acceptEdits` = accepte les éditions automatiquement |
| `maxTurns` | Nombre de tours max avant de s'arrêter |

---

### Les 3 sous-agents du repo

---

**Sous-agent 1 — `code-reviewer` (modèle : opus)**

**Rôle :** Review automatique après chaque changement significatif.

Il analyse sur 4 axes : sécurité, edge cases, qualité, tests. Il retourne un rapport structuré :
- Critique (bloquant)
- Avertissements (à corriger avant merge)
- Suggestions (non-bloquant)

Il n'a accès qu'aux outils de lecture (`Read, Grep, Glob`). Il ne peut pas modifier ton code — son rôle est d'analyser, pas d'agir.

On utilise `opus` parce que la sécurité et les edge cases demandent le meilleur raisonnement.

**Comment l'invoquer :**
```
Review le code que je viens d'écrire dans src/app/api/invoices/route.ts
```
Claude reconnaît la situation et invoque le sous-agent automatiquement — ou tu peux demander explicitement : *"Utilise le code-reviewer pour analyser ce fichier."*

→ **[Voir le fichier](https://github.com/RonaldPrecieux/claude-code-playbook/blob/main/.claude/agents/code-reviewer.md)**

---

**Sous-agent 2 — `explorer` (modèle : haiku)**

**Rôle :** Exploration du codebase sans toucher au contexte principal.

Quand tu veux comprendre comment fonctionne une partie de ton code, ce sous-agent explore à ta place. Il lit des fichiers, cherche des patterns, suit des imports — et te rapporte ce qu'il trouve, avec les références précises (`fichier:ligne`).

Il n'a **jamais** le droit de modifier un fichier. `Read, Grep, Glob, Bash` en lecture uniquement.

On utilise `haiku` : l'exploration est une tâche répétitive et intensive — `haiku` est 5x moins cher que `sonnet` pour le même résultat sur ce type de tâche.

**Comment l'invoquer :**
```
Comment fonctionne le système d'auth dans ce projet ?
Où est géré le webhook Stripe ?
Quels composants utilisent le hook useUser ?
```

→ **[Voir le fichier](https://github.com/RonaldPrecieux/claude-code-playbook/blob/main/.claude/agents/explorer.md)**

---

**Sous-agent 3 — `bug-fixer` (modèle : sonnet)**

**Rôle :** Fix autonome de bugs à partir d'un rapport d'erreur ou d'un test qui échoue.

Tu lui donnes : le message d'erreur, les logs, le test qui échoue. Il trouve la cause racine, applique le fix minimal, vérifie que les autres tests passent encore, et te sort un rapport.

Il a accès à `Read, Edit, Bash` — il peut modifier des fichiers et lancer des commandes.

**Règle centrale :** il ne fixe jamais le symptôme. Si l'erreur est en surface mais la cause est en profondeur, il descend jusqu'à la source.

**Comment l'invoquer :**
```
Fix ce bug : [colle ton stack trace ou ton message d'erreur]
```

→ **[Voir le fichier](https://github.com/RonaldPrecieux/claude-code-playbook/blob/main/.claude/agents/bug-fixer.md)**

---

## Partie 3 — Workflow de dev autonome

C'est le cœur du playbook. Ce workflow transforme Claude d'un assistant qui répond à un agent qui avance.

### Les 6 étapes

```
1. PLAN     →  Écrire tasks/todo.md avant tout code
2. VERIFY   →  Valider le plan — check in avant d'implémenter
3. BUILD    →  Implémenter en cochant les items au fur et à mesure
4. TEST     →  Prouver que ça marche — jamais juste "affirmer"
5. REVIEW   →  Documenter dans tasks/todo.md section Review
6. LEARN    →  Capturer les leçons dans tasks/lessons.md
```

---

### Étape 1 — Plan avant le code

Avant d'écrire une seule ligne, Claude écrit le plan dans `tasks/todo.md`.

```markdown
# Task : Ajouter la création de facture

## Plan
- [ ] Créer le modèle Prisma Invoice
- [ ] Écrire la migration
- [ ] Créer la route POST /api/invoices
- [ ] Ajouter la validation des inputs
- [ ] Écrire les tests
- [ ] Connecter au frontend
```

**Pourquoi c'est important :**
- Tu valides le plan avant qu'il commence — tu catches les malentendus tôt
- Claude a une feuille de route visible — il ne dérive pas
- Tu peux voir où il en est à tout moment

**Le Plan Mode (Ctrl+Shift+P dans Claude Code)** sert exactement à ça : Claude réfléchit et planifie sans écrire de code. Active-le pour les tâches avec 3+ étapes ou des décisions architecturales.

Si quelque chose déraille pendant l'implémentation : STOP. Re-planifie. Ne force pas.

---

### Étape 2 — Build avec suivi

Claude coche les items au fur et à mesure. Tu vois l'avancement en temps réel dans `tasks/todo.md`.

```markdown
## Plan
- [x] Créer le modèle Prisma Invoice
- [x] Écrire la migration
- [ ] Créer la route POST /api/invoices   ← en cours
- [ ] Ajouter la validation des inputs
```

---

### Étape 3 — Test avant de déclarer "fait"

**La règle :** Claude ne dit jamais "c'est fait" sans prouver que ça marche.

Preuves acceptables :
- Output d'un test qui passe
- Log de la commande exécutée
- Screenshot d'un comportement visible
- Diff avant/après pour une correction

La question à se poser : *"Est-ce qu'un dev senior approuverait ce résultat ?"*

---

### Étape 4 — Fix de bugs : autonome, pas de guidance

Quand Claude reçoit un bug report, il fixe. Il ne demande pas comment faire.

Il pointe les logs, les erreurs, les tests qui échouent — et il résout. Zéro context switching de ta part.

C'est le sous-agent `bug-fixer` qui gère ça.

---

### Étape 5 — Boucle d'apprentissage

**C'est la fonctionnalité la plus sous-utilisée de ce workflow.**

À chaque fois que tu corriges Claude, il met à jour `tasks/lessons.md` :

```markdown
## 2026-03-10 — Route API invoices
**Erreur :** A renvoyé les données sans vérifier l'auth
**Cause :** A implémenté le endpoint avant d'ajouter le middleware
**Règle :** Toujours commencer par getSession() et vérifier avant tout traitement
```

Au démarrage de la session suivante, Claude relit ce fichier. Il ne refera pas cette erreur.

Sur 10-15 sessions, tu accumules un fichier `lessons.md` qui contient toutes les erreurs déjà corrigées. Claude devient littéralement meilleur sur ton projet au fil du temps.

---

### Le système `tasks/`

```
tasks/
├── todo.md       ← plan + suivi de la session en cours
└── lessons.md    ← règles accumulées session après session
```

Templates dans le repo GitHub :
→ **[tasks/todo.md](https://github.com/RonaldPrecieux/claude-code-playbook/blob/main/tasks/todo.md)**
→ **[tasks/lessons.md](https://github.com/RonaldPrecieux/claude-code-playbook/blob/main/tasks/lessons.md)**

---

## Récapitulatif — Ce que tu construis

```
ton-projet/
├── CLAUDE.md                    ← mémoire permanente du projet
├── .claude/
│   └── agents/
│       ├── code-reviewer.md     ← review automatique
│       ├── explorer.md          ← exploration sans polluer le contexte
│       └── bug-fixer.md         ← fix autonome de bugs
└── tasks/
    ├── todo.md                  ← plan + suivi par session
    └── lessons.md               ← apprentissage cumulatif
```

**Ce que ça change concrètement :**

| Avant | Après |
|---|---|
| Tu réexpliques ton projet à chaque session | `CLAUDE.md` charge le contexte automatiquement |
| Claude pollue le contexte principal pendant l'exploration | `explorer` cherche dans un contexte isolé |
| Tu dois demander une review | `code-reviewer` s'invoque proactivement |
| Claude repose les mêmes questions | `lessons.md` capture les corrections une fois |
| "C'est fait" sans preuve | Test, log ou démonstration obligatoire |

---

## Pour aller plus loin

- [Repo officiel Claude Code](https://github.com/anthropics/claude-code) — exemples réels de Boris Cherny
- [Trail of Bits config](https://github.com/trailofbits/claude-code-config) — CLAUDE.md orienté sécurité
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — liste curated de ressources
- [Docs officielles](https://docs.anthropic.com/claude-code) — référence complète

**Fichiers prêts à copier → [github.com/RonaldPrecieux/claude-code-playbook](https://github.com/RonaldPrecieux/claude-code-playbook)**
