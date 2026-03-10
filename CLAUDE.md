# [Nom du projet]
[Description en 1-2 phrases — ce que fait le projet, pour qui, le problème qu'il résout]

## Stack
- **Frontend** : [Next.js 16 / React / Vue]
- **Backend** : [Node.js / FastAPI / Go]
- **Base de données** : [PostgreSQL / SQLite / MongoDB]
- **Auth** : [Better-Auth / NextAuth / Clerk]
- **ORM** : [Prisma / Drizzle]
- **Hébergement** : [Vercel / Railway / Fly.io]

## Commandes essentielles
```bash
npm run dev          # démarrer en local
npm run build        # build de production
npm test             # suite de tests complète
npm test -- -t "NomDuTest"   # test ciblé (préférer ça pendant le dev)
npm run lint         # lint
npx tsc --noEmit     # vérification des types uniquement
```

## Architecture
- `src/app/` — routes Next.js (App Router)
- `src/components/` — composants UI réutilisables
- `src/lib/` — logique métier, helpers, clients (DB, auth, stripe)
- `src/lib/db.ts` — client Prisma (singleton)
- `prisma/schema.prisma` — schéma de base de données
- `src/app/api/` — routes API (format : `/api/[ressource]/route.ts`)

## Style de code
- TypeScript strict — pas de `any`, pas de cast abusif
- ES Modules uniquement — pas de CommonJS
- Fonctions nommées, pas de fonctions anonymes dans les exports
- Commits au format conventionnel : `feat:`, `fix:`, `chore:`, `docs:`

## Workflow git
- Branches : `feat/nom-feature`, `fix/description-bug`, `chore/action`
- Jamais committer directement sur `main`
- PR avec description expliquant le "pourquoi", pas le "quoi"
- Tests qui passent avant tout commit

## Variables d'environnement requises
```
DATABASE_URL=
NEXTAUTH_SECRET=
STRIPE_SECRET_KEY=
RESEND_API_KEY=
```
Voir `.env.example` pour les valeurs de développement.

## IMPORTANT
- IMPORTANT : Ne jamais exposer `DATABASE_URL` ou les clés Stripe dans le code client
- IMPORTANT : Toujours utiliser le client Prisma depuis `src/lib/db.ts`, pas d'instanciation directe
- IMPORTANT : Les routes API doivent valider l'auth avant tout traitement
- Consulte `tasks/lessons.md` au démarrage pour les patterns à éviter dans ce projet

## Workflow autonome
1. Écrire le plan dans `tasks/todo.md` avant tout code
2. Marquer les items au fur et à mesure
3. Ne jamais déclarer "fait" sans prouver que ça marche (tests, logs, démonstration)
4. Après une correction : mettre à jour `tasks/lessons.md`
