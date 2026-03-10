# Claude Code Playbook

> Le guide opérationnel pour transformer Claude Code en workflow de développement autonome.
> Basé sur les best practices officielles d'Anthropic publiées par **Boris Cherny** (créateur de Claude Code),
> la documentation `docs.anthropic.com`, le repo `anthropics/claude-code`, et des sources validées sur X et GitHub.

---

## Ce que tu trouveras ici

| Fichier / Dossier | Contenu |
|---|---|
| `CLAUDE.md` | Template CLAUDE.md prêt à copier dans ton projet |
| `.claude/agents/` | 3 sous-agents prêts à l'emploi |
| `tasks/todo.md` | Template de gestion de tâches |
| `tasks/lessons.md` | Template de boucle d'auto-amélioration |
| Ce README | Workflow complet + explication de chaque section |

---

## PARTIE 1 — Comprendre CLAUDE.md

### C'est quoi

`CLAUDE.md` est le fichier de configuration que Claude lit **automatiquement** au démarrage de chaque session.
C'est ton moyen de donner à Claude un contexte permanent sans le répéter à chaque fois.

Pense-y comme le `README` que tu écrirais pour un nouveau dev qui rejoint ton équipe —
sauf que ce dev arrive avec zéro contexte et une mémoire vierge à chaque session.

### Où le mettre

```
/etc/claude-code/CLAUDE.md     ← entreprise, tous les utilisateurs (le plus prioritaire)
~/.claude/CLAUDE.md            ← personnel, tous tes projets
./CLAUDE.md                    ← projet, partagé via git (recommandé pour débuter)
./.claude/CLAUDE.md            ← projet, toujours chargé
src/auth/CLAUDE.md             ← chargé uniquement quand Claude touche des fichiers dans ce dossier
```

**Priorité** : `/etc/` > `~/.claude/` > `./.claude/` > `./`

### Règle d'or (officielle Anthropic)

> *"Pour chaque ligne, demande-toi : est-ce que la supprimer ferait faire des erreurs à Claude ?
> Si non, supprime-la."*

**À inclure :**
- Commandes build/test/lint non-évidentes
- Conventions de code spécifiques à ton projet
- Architecture et décisions techniques importantes
- Variables d'environnement requises
- Gotchas et comportements non-évidents

**À exclure :**
- Ce que Claude peut déduire en lisant ton code
- Conventions standard du langage qu'il connaît déjà
- Documentation API détaillée (mets un lien)
- Tout ce qui change souvent
- "Écris du code propre" — il sait déjà

### Taille cible

- **50–80 lignes** : sweet spot validé par la communauté
- **Max 200 lignes** : au-delà, l'adhérence baisse
- **Utilise `@imports`** pour les gros projets :

```markdown
# Conventions détaillées : @docs/conventions.md
# Instructions git : @docs/git-workflow.md
```

---

## PARTIE 2 — Structure expliquée section par section

```markdown
# [Nom du projet]
[Description en 1-2 phrases. Ce que fait le projet, pour qui.]

## Stack
[Frameworks, versions, libs clés — Claude s'en sert pour inférer des choses]

## Commandes
- Build : `npm run build`
- Test : `npm test -- --testPathPattern=NomDuTest` (tests ciblés, pas la suite complète)
- Lint : `npm run lint`
- Type check : `npx tsc --noEmit`

## Architecture
[Où vivent les routes API, le client DB, le système d'auth, les décisions clés]

## Style de code
[Règles qui diffèrent des defaults — pas "écris du code lisible"]

## Workflow
[Naming des branches, format des commits, conventions PR]

## Environnement
[Vars d'env requises, quirks de setup local]

## IMPORTANT
[Comportements critiques non-évidents — commence par IMPORTANT:]
```

---

## PARTIE 3 — Workflow de développement autonome

Basé sur le Workflow Orchestration pattern validé en production.

### Le cycle en 6 étapes

```
1. PLAN    → Écrire tasks/todo.md avant tout code
2. VERIFY  → Valider le plan avant de commencer
3. BUILD   → Implémenter en marquant les items au fur et à mesure
4. TEST    → Jamais "done" sans preuve que ça marche
5. REVIEW  → Documenter dans tasks/todo.md section Review
6. LEARN   → Capturer les leçons dans tasks/lessons.md
```

### Plan Mode (Ctrl+Shift+P)

Utilise le Plan Mode pour **tout ce qui fait 3+ étapes ou implique des décisions architecturales**.

- Si quelque chose déraille : STOP, re-planifie, ne force pas
- Utilise le Plan Mode pour les étapes de vérification, pas seulement pour construire
- Écris des specs détaillées en amont — réduit l'ambiguïté, accélère l'exécution

### Stratégie sous-agents

```
Recherche / exploration     → sous-agent (préserve le contexte principal)
Analyse parallèle           → sous-agents en parallèle
Tâches longues (>20 tours)  → sous-agent avec context: fork
Review de code              → sous-agent dédié (regard neuf)
```

### Boucle d'auto-amélioration

**Après chaque correction :**
1. Ouvre `tasks/lessons.md`
2. Écris le pattern qui a échoué
3. Écris la règle pour ne pas répéter

C'est ce qui transforme une session one-shot en apprentissage cumulatif.

### Vérification avant "Done"

La question à se poser avant de valider : *"Est-ce qu'un dev senior approuverait ça ?"*

- Lance les tests, vérifie les logs
- Diff le comportement entre main et tes changements si pertinent
- Démontre que ça marche — ne l'affirme pas

### Fix de bugs autonome

Quand Claude reçoit un bug report : **il fixe, il ne demande pas**. Il pointe les logs, les erreurs, les tests qui échouent — et il résout. Zéro context switching requis de ta part.

---

## PARTIE 4 — Les sous-agents expliqués

### C'est quoi

Un sous-agent = un fichier `.md` dans `.claude/agents/` qui définit une instance Claude spécialisée.
Il a ses propres outils autorisés, son propre modèle, ses propres instructions.

### Format du fichier

```markdown
---
name: nom-du-sous-agent
description: Ce qu'il fait. Utiliser quand [situation]. (Claude lit ça pour l'auto-invocation)
tools: Read, Grep, Glob           # outils autorisés
model: sonnet                     # sonnet | opus | haiku
permissionMode: default           # default | acceptEdits | dontAsk
maxTurns: 20
---

Instructions du sous-agent ici.
```

### Où les mettre

```
~/.claude/agents/nom.md      ← disponible dans tous tes projets
.claude/agents/nom.md        ← spécifique au projet
```

### Les 3 sous-agents de ce repo

Voir `.claude/agents/` :

| Fichier | Rôle | Modèle |
|---|---|---|
| `code-reviewer.md` | Review sécurité + qualité après chaque changement | opus |
| `explorer.md` | Exploration codebase sans toucher au contexte principal | haiku |
| `bug-fixer.md` | Fix autonome de bugs à partir de logs/erreurs | sonnet |

---

## PARTIE 5 — Gestion des tâches

### Structure `tasks/`

```
tasks/
├── todo.md       ← plan + suivi de la session en cours
└── lessons.md    ← règles accumulées session après session
```

### Format `todo.md`

```markdown
# Task : [Nom de la tâche]

## Plan
- [ ] Étape 1
- [ ] Étape 2
- [ ] Étape 3

## En cours
[Notes de progression]

## Fait
- [x] Étape 1 — résultat

## Review
[Résumé des changements, comportement avant/après, tests passés]
```

### Format `lessons.md`

```markdown
# Lessons

## [Date] — [Contexte]
**Erreur :** Ce qui s'est mal passé
**Cause :** Pourquoi ça s'est passé
**Règle :** Ce que Claude doit faire différemment à l'avenir
```

---

## Ressources

- [Documentation officielle Claude Code](https://docs.anthropic.com/claude-code)
- [Repo officiel anthropics/claude-code](https://github.com/anthropics/claude-code)
- [Trail of Bits claude-code-config](https://github.com/trailofbits/claude-code-config) — sécurité avancée
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — liste curated
- [abhishekray07/claude-md-templates](https://github.com/abhishekray07/claude-md-templates) — templates

---

*Maintenu par Ronald GOUDOU — basé sur les pratiques publiées par Boris Cherny @ Anthropic*
