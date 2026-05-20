# Ui — Home Base d'Erwan

Base de connaissances locale pour coder des applis, sites et autres. Tout ce dossier est consultable par Claude sur demande.

Date d'init : 2026-05-13

---

## 1. Structure du dossier

```
Ui/
├── INDEX.md                ← ce fichier (point d'entrée)
├── CLAUDE.md               ← instructions pour Claude quand il bosse ici
├── components/             ← composants 21st.dev (code + registry JSON)
│   ├── README.md           ← table récap de tous les composants
│   ├── *.tsx               ← code source extrait, prêt à copier
│   └── *.json              ← payload registry shadcn d'origine
└── skills/
    └── ui-ux-pro-max-skill/  ← skill design intelligence (UI UX Pro Max v2.5.0)
        ├── src/ui-ux-pro-max/  ← data CSV + scripts Python + templates
        ├── cli/                ← uipro-cli (TypeScript, deps installées)
        └── README.md
```

## 2. Projet Next.js cible

Les composants sont prêts à être collés dans le projet Next.js existant :

**`/Users/erwangueganic/ui-library/`** (Next 16, React 19, Tailwind 4, shadcn)

> ⚠️ Cette version de Next.js a des breaking changes vs ce que Claude connaît par défaut. Avant d'écrire du code Next dans ce projet, voir `ui-library/AGENTS.md` et lire le guide pertinent dans `ui-library/node_modules/next/dist/docs/`.

Dépendances déjà installées pour faire tourner les composants :
- `framer-motion`, `motion`, `gsap`, `@gsap/react`
- `remotion`, `@remotion/player`
- `react-icons`, `lucide-react`
- `class-variance-authority`, `clsx`, `tailwind-merge`, `tw-animate-css`
- `shadcn`, `@base-ui/react`

Pour ajouter d'autres composants 21st.dev plus tard :
```bash
cd /Users/erwangueganic/ui-library
npx shadcn@latest add "https://21st.dev/r/<author>/<slug>"
```

## 3. Composants disponibles

Voir [components/README.md](components/README.md) pour la table complète avec props, deps, et description de chacun. Quick list :

| Slug | Auteur | Catégorie | Deps clés |
|---|---|---|---|
| marker-highlight | Remocn | Animation texte (video) | remotion |
| grid-pixelate-wipe | Remocn | Transition (video) | remotion |
| remocn-perspective-marquee | Remocn | Marquee 3D | remotion |
| tilt-card | tom_ui | Card interactive | — |
| shimmer-text | tom_ui | Animation texte | motion |
| credit-card-form | rahil1202 | Formulaire | — |
| story-scroll | boudjadjasamira | Scroll storytelling | gsap |
| stack-feature-section | ruixenui | Section features | next, react-icons, shadcn/button |
| curtain-theme-toggle | fatih-developer | Theme toggle animé | — |
| ai-prompt-box | community | Champ prompt IA (textarea + upload + voice + toggles Search/Think/Canvas) | @radix-ui/react-tooltip, @radix-ui/react-dialog, framer-motion, lucide-react |
| tube-cursor | Rahil Vahora | Hero fullscreen WebGL — tubes animés au curseur, click = random colors | — (three.js chargé en CDN runtime) |
| integration-hero | community | Section hero "Integrations" — 2 rangées de logos en marquee + CTA, dark mode | shadcn/button (`npx shadcn add button`) |
| cinematic-landing-hero | community | Hero scroll-driven GSAP — depth card + iPhone mockup + CTAs App Store/Google Play | gsap (+ ScrollTrigger), `@/lib/utils` |
| glassmorphism-trust-hero | community | Hero 2 colonnes — stats card glass + marquee logos clients + trust signals | lucide-react |
| card-stack | ruixen | Carousel 3D en éventail — drag/swipe, autoplay, clavier, dots, generic typé | framer-motion, lucide-react, next |
| splite | spline | Scène 3D interactive Spline (lazy/Suspense) | @splinetool/react-spline, @splinetool/runtime |
| spotlight | aceternity | Spotlight SVG flou statique (projecteur section sombre) | — (keyframe `animate-spotlight` à ajouter) |
| spotlight-cursor | ibelick | Spotlight qui suit le curseur (radial gradient, spring) | framer-motion |
| scroll-expansion-hero | community | Média (vidéo/image) qui s'agrandit au scroll + titre qui se sépare | framer-motion, next/image |

## 4. Skill UI UX Pro Max — ce qu'il contient

Le skill **UI/UX Pro Max v2.5.0** (NextLevelBuilder) est une mine de données design. Tout est sous `skills/ui-ux-pro-max-skill/src/ui-ux-pro-max/data/`.

### Fichiers CSV utiles (à grep / lire au besoin)

| Fichier | Contenu |
|---|---|
| `colors.csv` | 161 palettes par type de produit (SaaS, e-commerce, etc.) avec couleurs WCAG-compliant |
| `styles.csv` | 67 styles UI (Minimalism, Neumorphism, Glassmorphism…) avec keywords, effets, do/don't |
| `typography.csv` | 57 font pairings Google Fonts avec URL d'import + config Tailwind |
| `ui-reasoning.csv` | 161 règles de raisonnement : quel pattern pour quel produit |
| `ux-guidelines.csv` | 99 règles UX avec code examples good/bad |
| `design.csv` | Patterns de design système |
| `landing.csv` | Patterns de landing page (Hero-centric, etc.) |
| `products.csv` | Catalogue de types de produits |
| `charts.csv` | 25 types de charts |
| `icons.csv` | Référence d'icon libraries |
| `app-interface.csv` | Patterns d'interface d'app |
| `react-performance.csv` | Règles de perf React |
| `google-fonts.csv` | Liste Google Fonts |
| `draft.csv` | Brouillons / WIP |
| `stacks/*.csv` | Conventions par stack : nextjs, react, vue, svelte, angular, astro, flutter, react-native, swiftui, jetpack-compose, threejs, shadcn, html-tailwind, laravel, nuxtjs, nuxt-ui |

### Scripts Python (`src/ui-ux-pro-max/scripts/`)
- `core.py`, `design_system.py`, `search.py` — moteurs de recherche / génération de design system

### Templates (`src/ui-ux-pro-max/templates/`)
- `base/` — templates de base
- `platforms/` — templates spécifiques (Claude, Cursor, etc.)

### CLI `uipro` (déjà installé localement)
```bash
cd /Users/erwangueganic/Ui/skills/ui-ux-pro-max-skill/cli
bun run dev -- init --ai claude    # ou npm via dist build
```
Le CLI sert à installer le skill dans l'environnement d'un assistant AI (Claude, Cursor, etc.) — utile si tu veux le brancher comme skill natif un jour.

## 5. Comment Claude se sert de cette base

Quand tu me demandes de coder qqch (appli, site, landing, formulaire…), je viens piocher ici :

1. **Choix du style** → `styles.csv` + `ui-reasoning.csv` pour décider du pattern.
2. **Couleurs** → `colors.csv` selon le type de produit (SaaS, médical, etc.).
3. **Typographie** → `typography.csv` pour les font pairings.
4. **UX checks** → `ux-guidelines.csv` avant de livrer.
5. **Stack** → `stacks/<framework>.csv` pour les conventions.
6. **Composants prêts à coller** → `components/*.tsx`.

Pour faire ça je lis directement les CSV (ils sont courts) ou je grep dedans selon le besoin.

## 6. Liens utiles

- Skill homepage : https://uupm.cc
- Skill repo : https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Source des composants : https://21st.dev/community
- Doc shadcn (pour installer plus de composants) : https://ui.shadcn.com/docs/cli
