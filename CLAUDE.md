# Instructions Claude — dossier Ui/

Ce dossier est la base de connaissances UI/UX d'Erwan. Quand l'utilisateur te demande de coder une appli, un site, une landing, un formulaire, un composant — viens piocher ici **avant** de générer du code from scratch.

## Workflow attendu

1. **Lis [INDEX.md](INDEX.md)** d'abord pour la cartographie complète.
2. **Choisis le style** : grep dans `skills/ui-ux-pro-max-skill/src/ui-ux-pro-max/data/styles.csv` + `ui-reasoning.csv` selon le type de produit demandé.
3. **Choisis la palette** : `data/colors.csv` (la colonne "Product Type" matche les domaines : SaaS, médical, e-commerce, fintech, etc.).
4. **Choisis la typo** : `data/typography.csv`.
5. **Vérifie les règles UX** : `data/ux-guidelines.csv`.
6. **Stack** : `data/stacks/<framework>.csv` pour les conventions du framework cible.
7. **Composants** : si un des composants dans `components/` correspond au besoin, utilise-le tel quel — ne re-code pas. La liste est dans [components/README.md](components/README.md).

## Projet Next.js cible

Code à intégrer normalement dans `/Users/erwangueganic/ui-library/` (Next 16, React 19, Tailwind 4). Les deps des composants y sont déjà installées (voir INDEX.md §2).

## Règles

- Les CSV sont courts → tu peux les lire entièrement avec `Read`. Pour les longs, `grep` cible la ligne pertinente.
- Erwan parle FR informel — réponds dans le même registre.
- Ne génère un nouveau design system from scratch que si rien dans la base ne colle.
