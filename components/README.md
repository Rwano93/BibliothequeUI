# Composants — table de référence

Tous les composants viennent de [21st.dev/community](https://21st.dev/community).

Chaque composant existe en deux fichiers ici :
- `<slug>.tsx` — code source extrait, prêt à coller dans `ui-library/src/components/ui/`
- `<slug>.json` — payload registry shadcn d'origine (utile pour `npx shadcn add`)

Pour installer un de ces composants dans le projet Next.js plutôt que de copier le fichier :
```bash
cd /Users/erwangueganic/ui-library
npx shadcn@latest add "https://21st.dev/r/<author>/<slug>"
```

---

## 1. marker-highlight — Remocn

**Effet** : texte avec surlignage au marqueur animé. Construit avec **Remotion** (video frame-based, ne fonctionne qu'à l'intérieur d'un `<Player>` ou d'une `<Composition>` Remotion).

**Deps** : `remotion`, `@remotion/player`

**Import** : `import { MarkerHighlight } from "@/components/ui/marker-highlight"`

**Props** :
```ts
{
  before?: string;            // texte avant le surlignage
  highlight: string;          // texte surligné (requis)
  after?: string;             // texte après
  markerColor?: string;       // défaut "#facc15" (jaune)
  baseColor?: string;         // défaut "#171717"
  highlightedTextColor?: string;
  backgroundColor?: string;   // défaut "#ffffff"
  fontSize?: number;          // défaut 72
  fontWeight?: number;        // défaut 600
  speed?: number;             // défaut 1
  className?: string;
}
```

---

## 2. grid-pixelate-wipe — Remocn

**Effet** : transition pixelisée entre deux contenus (wave / diagonal / spiral). **Remotion**.

**Deps** : `remotion`, `@remotion/player`

**Import** : `import { GridPixelateWipe } from "@/components/ui/grid-pixelate-wipe"`

**Props** :
```ts
{
  from?: ReactNode;
  to?: ReactNode;
  cols?: number;              // défaut 12
  rows?: number;              // défaut 7
  pattern?: "wave" | "diagonal" | "spiral";  // défaut "wave"
  transitionStart?: number;
  transitionDuration?: number;  // défaut 30
  cellFadeFrames?: number;    // défaut 4
  speed?: number;             // défaut 1
  className?: string;
}
```

---

## 3. remocn-perspective-marquee — Remocn

**Effet** : marquee 3D en perspective. **Remotion**.

**Deps** : `remotion`, `@remotion/player`

**Import** : `import { PerspectiveMarquee } from "@/components/ui/remocn-perspective-marquee"`

**Props** :
```ts
{
  items?: string[];
  fontSize?: number;          // défaut 84
  color?: string;             // défaut "#fafafa"
  fontWeight?: number;        // défaut 700
  pixelsPerFrame?: number;    // défaut 2
  rotateY?: number;           // défaut -28
  rotateX?: number;           // défaut 8
  perspective?: number;       // défaut 1200
  fadeColor?: string;         // défaut "#050505"
  background?: string;        // défaut "#050505"
  speed?: number;             // défaut 1
  className?: string;
}
```

---

## 4. tilt-card — tom_ui

**Effet** : carte qui s'incline au survol, avec spotlight. Pas de dépendance externe (vanilla React).

**Import** : `import { TiltCard } from "@/components/ui/tilt-card"`

**Props** :
```ts
{
  tiltLimit?: number;         // angle max en degrés, défaut 15
  scale?: number;             // facteur de scale au hover, défaut 1.05
  perspective?: number;       // défaut 1200
  effect?: "gravitate" | "evade";  // suit ou fuit le curseur, défaut "evade"
  spotlight?: boolean;        // défaut true
  className?: string;
  style?: React.CSSProperties;
  children?: React.ReactNode;
}
```

---

## 5. shimmer-text — tom_ui

**Effet** : texte avec animation shimmer (style loading skeleton). Variantes shadcn.

**Deps** : `motion`

**Import** : `import { ShimmerText } from "@/components/ui/shimmer-text"`

**Props** :
```ts
{
  children: React.ReactNode;
  className?: string;
  variant?: "default" | "secondary" | "destructive" | ...;
  duration?: number;
  delay?: number;
  spread?: number;
}
```

---

## 6. credit-card-form — rahil1202

**Effet** : formulaire de carte bancaire avec carte 3D flip (front/back), validation, masking. Aucune dépendance externe.

**Import** : `import { CreditCardForm } from "@/components/ui/credit-card-form"`

**Props** :
```ts
{
  defaultNumber?: string;
  defaultHolder?: string;
  defaultMonth?: string;       // "01".."12"
  defaultYear?: string;        // "2025"
  defaultCVV?: string;
  maskMiddle?: boolean;        // masque les chiffres 5..12 avec *
  ring1?: string;              // gradient accent ring
  ring2?: string;
  showSubmit?: boolean;
  onChange?: (state, validity) => void;
  onSubmit?: (state, validity) => void;
  className?: string;
}
```

Exports aussi : `CardState`, `CardValidity` (types).

---

## 7. story-scroll — boudjadjasamira

**Effet** : section scroll storytelling animée avec GSAP ScrollTrigger.

**Deps** : `gsap`, `@gsap/react`

**Import** :
```ts
import FlowArt, { FlowSection } from "@/components/ui/story-scroll"
```

**Props `FlowArt`** :
```ts
{
  children: React.ReactNode;
  className?: string;
  'aria-label'?: string;
}
```

**Props `FlowSection`** :
```ts
{
  className?: string;
  style?: React.CSSProperties;
  children: React.ReactNode;
  'aria-label'?: string;
}
```

---

## 8. stack-feature-section — ruixenui

**Effet** : section "features" avec stack visuel, icônes, et bouton CTA shadcn.

**Deps** : `next`, `react-icons` + composant shadcn `button` à installer séparément (`npx shadcn add button`).

**Import** : `import FeatureSection from "@/components/ui/stack-feature-section"` (export default)

**Props** : aucune — section figée (à personnaliser en éditant le fichier).

---

## 9. ai-prompt-box — community

**Effet** : champ de prompt façon ChatGPT/Claude — textarea auto-resize, upload d'image (drag/drop + paste + bouton), preview thumbnail, toggles Search/Think/Canvas avec animations, enregistrement vocal avec visualizer, bouton d'envoi contextuel. Thème dark, design [#1F2023] / [#444444].

**Deps externes** : `@radix-ui/react-tooltip`, `@radix-ui/react-dialog`, `lucide-react`, `framer-motion`

**Install** :
```bash
cd /Users/erwangueganic/ui-library
bun add @radix-ui/react-tooltip @radix-ui/react-dialog lucide-react framer-motion
```
(`lucide-react` + `framer-motion` sont déjà dans le projet, ne réinstalle que les deux Radix.)

**Import** : `import { PromptInputBox } from "@/components/ui/ai-prompt-box"`

**Props** :
```ts
{
  onSend?: (message: string, files?: File[]) => void;
  isLoading?: boolean;
  placeholder?: string;        // défaut "Type your message here..."
  className?: string;
}
```

**Comportement du `message` envoyé** : préfixé selon le toggle actif :
- toggle Search ON  → `[Search: <texte>]`
- toggle Think ON   → `[Think: <texte>]`
- toggle Canvas ON  → `[Canvas: <texte>]`
- voice            → `[Voice message - <duration> seconds]`

**Demo** : voir `ai-prompt-box.demo.tsx` (fond gradient radial chaud, box 500px centrée).

**Note SSR** : l'injection de scrollbar CSS est wrappée dans un guard `typeof document !== "undefined"` — safe en RSC/Next 16.

---

## 10. curtain-theme-toggle — fatih-developer

**Effet** : toggle de thème light/dark avec animation "rideau" qui descend/remonte. Inclut une variante AppBar complète.

**Import** : `import { ThemeToggle } from "@/components/ui/curtain-theme-toggle"`

**Props** :
```ts
{
  variant?: "default" | "appbar" | "icon";  // défaut "default"
  appBarProps?: AppBarProps;
  defaultTheme?: "light" | "dark";
  barHeight?: number;          // défaut 44 (default) / 60 (appbar)
  buttonSize?: number;         // défaut 36
  duration?: number;           // défaut 550 ms
  onThemeChange?: (theme) => void;
  children?: React.ReactNode;
}
```

`AppBarProps` :
```ts
{
  logo?: ReactNode;
  appName?: string;
  onSearch?: (query: string) => void;
  userAvatar?: ReactNode;
  userName?: string;
}
```

Exporte aussi le type `Theme = "light" | "dark"`.

---

## 11. tube-cursor — Rahil Vahora

**Effet** : hero fullscreen avec fond canvas WebGL — tubes animés colorés qui suivent le curseur, lights dynamiques, click pour randomiser les couleurs. Texte hero (title / subtitle / caption) centré par-dessus en blanc avec drop-shadow.

**Deps externes** : **aucune** à installer. Three.js + l'effet sont chargés en runtime depuis jsdelivr (`threejs-components@0.0.19`) via dynamic import. Nécessite donc internet au runtime côté client.

**Import** : `import { TubesCursor } from "@/components/ui/tube-cursor"`

**Props** :
```ts
{
  title?: string;                  // défaut "Tubes"
  subtitle?: string;               // défaut "Cursor"
  caption?: string;                // défaut "WebGPU / WebGL"
  initialColors?: string[];        // couleurs des tubes, défaut 3 (rose/vert/violet)
  lightColors?: string[];          // couleurs des lights, défaut 4
  lightIntensity?: number;         // défaut 200
  titleSize?: string;              // classes Tailwind, défaut "text-[80px]"
  subtitleSize?: string;           // défaut "text-[60px]"
  captionSize?: string;            // défaut "text-base"
  enableRandomizeOnClick?: boolean;// click body = nouvelles couleurs, défaut true
  className?: string;
}
```

**Layout** : fullscreen forcé (`h-screen w-screen`), `canvas` en `fixed inset-0`. À utiliser comme section hero d'une landing, pas comme widget embedded.

**Gotchas** :
- `initialColors` / `lightColors` sont dans la deps array du `useEffect` → si le parent passe des littéraux inline, chaque re-render ré-initialise la scène 3D. Pour un hero figé c'est ok ; sinon `useMemo` ces arrays au niveau du parent.
- Dynamic import depuis CDN avec `webpackIgnore` — fonctionne avec Turbopack (Next 16) mais à valider la première fois. Si bloqué par une CSP stricte, ajouter `cdn.jsdelivr.net` aux sources autorisées.
- `"use client"` requis (déjà présent).

**Demo** : voir `tube-cursor.demo.tsx`.

---

## 12. integration-hero — community

**Effet** : section hero "Integrations" — badge `⚡ Integrations`, titre, sub, CTA "Get started", puis deux rangées de logos d'apps qui défilent en marquee (row 1 → gauche, row 2 → droite), avec fade gradients sur les bords. Background grid radial dotted. Compatible dark mode (`bg-white dark:bg-black`).

**Deps externes** : `Button` shadcn — donc indirectement `@radix-ui/react-slot` et `class-variance-authority`. Installation :
```bash
cd /Users/erwangueganic/ui-library
npx shadcn@latest add button
```
(Ça installe le Button + ses deps + ajoute `cn` dans `src/lib/utils.ts` si pas déjà là.)

**Icons** : 14 logos d'apps chargés depuis `cdn-icons-png.flaticon.com` (Apple, Twitter, Discord, FB, Insta, Pinterest, Spotify côté row 1 ; GitHub, Notion, Telegram, Apple bis, etc. côté row 2). Pas d'asset local. Si CSP stricte → autoriser `cdn-icons-png.flaticon.com` dans `img-src`.

**Import** : `import IntegrationHero from "@/components/ui/integration-hero"` (export default)

**Props** : aucune. Section figée — pour changer titre / sub / icônes / texte du bouton il faut éditer le fichier directement. Refactor possible plus tard si besoin de la réutiliser plusieurs fois avec des contenus différents.

**Animation** : marquee CSS pure via `styled-jsx` embarqué (`<style jsx>`). Boucle de 30s par rangée, seamless grâce au `translateX(-50%)` sur un contenu répété 4x.

**Demo** : voir `integration-hero.demo.tsx`.

---

## 13. cinematic-landing-hero — community

**Effet** : hero scroll-driven cinématique GSAP — gros tagline en deux lignes (track + reveal), puis carte premium "depth card" (gradient bleu profond) qui monte du bas, s'étend en plein écran, révèle un mockup iPhone réaliste (Dynamic Island, hardware buttons, widgets, progress ring animé avec counter), avec floating badges glass, puis se réduit pour révéler les CTAs App Store / Google Play en boutons tactiles. **~7000px de scroll pinné**, parallaxe 3D du mockup au mouvement souris, film grain et grid background.

**Deps externes** : **`gsap`** (avec ScrollTrigger). Le `cn` utility est attendu dans `@/lib/utils` (fourni par shadcn init).
```bash
cd /Users/erwangueganic/ui-library
bun add gsap
# si `@/lib/utils` pas encore là : npx shadcn@latest init (et accepter le défaut)
```

**Import** : `import { CinematicHero } from "@/components/ui/cinematic-landing-hero"`

**Props** (toutes optionnelles, defaults pour app "Sobers" 12-step recovery — à override pour ton produit) :
```ts
{
  brandName?: string;                 // défaut "Sobers" — gros mot en CAPS
  tagline1?: string;                  // ligne 1 du hero
  tagline2?: string;                  // ligne 2 (revealed via clip-path)
  cardHeading?: string;               // titre dans la depth card
  cardDescription?: React.ReactNode;  // accepte du JSX
  metricValue?: number;               // chiffre dans la progress ring du phone (animé de 0 à cette valeur)
  metricLabel?: string;               // label sous le chiffre (ex "Days Sober")
  ctaHeading?: string;                // headline finale
  ctaDescription?: string;            // sous-texte de la CTA
  className?: string;
}
```

**Variables Tailwind requises** : utilise `var(--color-foreground)`, `var(--color-background)` et `text-muted-foreground` (Tailwind v4 + shadcn theme). Le projet `ui-library/` a déjà ça en Tailwind v4.

**Gotchas** :
- **Composant lourd** : ~7000px de scroll, GSAP ScrollTrigger pinné. À utiliser comme hero unique de page (landing top-of-funnel), pas en milieu de page.
- **Suit le scroll global** → encapsule-le dans une page dédiée et garde le contenu suivant en dessous, séparé par un padding-top conséquent.
- Le mockup iPhone est hardcodé en design "tracking app" (rings, widgets) — pour un autre produit (ex auto, dashboard), il faudrait modifier l'intérieur de l'écran directement dans le fichier.
- `"use client"` requis (déjà présent).
- Crée son propre `<style dangerouslySetInnerHTML>` au runtime — ok en SSR/RSC car React le rend post-hydration.

**Demo** : voir `cinematic-landing-hero.demo.tsx`.

---

## 14. glassmorphism-trust-hero — community

**Effet** : hero deux colonnes — à gauche badge + grand titre tracking-tight (avec mot accentué en gradient white→amber), description et CTAs (primary white + outline glass) ; à droite deux cartes glassmorphism empilées : stats card (progress bar 98%, mini stats grid, pills ACTIVE/PREMIUM avec ping animé) + marquee card de logos clients (icônes lucide en place des PNG, grayscale → couleur au hover). Background image masqué top/bottom (gradient mask).

**Deps externes** : `lucide-react` uniquement (déjà installé dans `ui-library/`).

**Import** : `import HeroSection from "@/components/ui/glassmorphism-trust-hero"` (export default)

**Props** : aucune — section figée (badge, titre, description, stats, logos hardcodés dans le fichier). À éditer directement pour adapter au produit.

**Image background** : URL Unsplash (`photo-1451187580459-43490279c0fa` — abstract dark digital) à 40% d'opacité avec mask top/bottom. Dégrade gracieusement vers le `zinc-950` si l'image ne charge pas.

**Animations** : `fadeSlideIn` au mount (staggered via classes `delay-100..500`) + `marquee` 40s linear infinite pour les logos. CSS scoped via `<style>` inline.

**Bon cas d'usage** : landing top-of-funnel quand t'as besoin de **trust signals visibles immédiatement** (stats, logos clients, satisfaction) sans scroll. Plus statique que [cinematic-landing-hero](cinematic-landing-hero.tsx) — pas de scroll trigger, charge instantanée.

**Demo** : voir `glassmorphism-trust-hero.demo.tsx`.

---

## 15. card-stack — ruixen

**Effet** : carousel 3D en éventail (fan/stack) — les cartes se déploient en arc avec perspective et profondeur, la carte active est mise en avant (lift + scale). Navigation : drag/swipe sur la carte active, clic sur une carte inactive pour la centrer, flèches clavier ←/→, dots, autoplay optionnel (pause au hover). Générique typé : `CardStack<T extends CardStackItem>`.

**Deps externes** : `framer-motion`, `lucide-react`, `next` (utilise `next/link` + `next/image` non, juste `Link`). Toutes déjà dans `ui-library/`.

**Import** :
```ts
import { CardStack, CardStackItem } from "@/components/ui/card-stack"
```

**Props principales** :
```ts
{
  items: T[];                  // requis — { id, title, description?, imageSrc?, href?, tag? }
  initialIndex?: number;       // défaut 0
  maxVisible?: number;         // cartes visibles autour de l'active, défaut 7 (impair conseillé)
  cardWidth?: number;          // défaut 520
  cardHeight?: number;         // défaut 320
  overlap?: number;            // 0..0.8, chevauchement, défaut 0.48
  spreadDeg?: number;          // angle total de l'éventail, défaut 48
  perspectivePx?: number;      // défaut 1100
  depthPx?: number;            // recul en Z des cartes, défaut 140
  tiltXDeg?: number;           // inclinaison des inactives, défaut 12
  activeLiftPx?: number;       // défaut 22
  activeScale?: number;        // défaut 1.03
  inactiveScale?: number;      // défaut 0.94
  springStiffness?: number;    // défaut 280
  springDamping?: number;      // défaut 28
  loop?: boolean;              // défaut true
  autoAdvance?: boolean;       // défaut false
  intervalMs?: number;         // défaut 2800 (min 700)
  pauseOnHover?: boolean;      // défaut true
  showDots?: boolean;          // défaut true
  className?: string;
  onChangeIndex?: (index: number, item: T) => void;
  renderCard?: (item: T, state: { active: boolean }) => React.ReactNode;  // custom render
}
```

**Accessibilité / motion** : respecte `prefers-reduced-motion` (désactive autoplay + animations d'entrée). Stage focusable au clavier.

**Gotchas** :
- `"use client"` requis (déjà présent).
- Dépend de `next/link` → pour un projet **non-Next** (Vite/CRA), remplace `import Link from "next/link"` par un `<a>` simple.
- `renderCard` permet de remplacer entièrement le rendu de carte (le défaut affiche image + titre + description avec gradient).
- Le `translateZ` est appliqué via un wrapper enfant (framer n'anime pas translateZ de façon fiable dans `animate`).

**Demo** : voir `card-stack.demo.tsx` (5 cartes bagnoles de luxe, images Unsplash, autoplay 2s).

---

## 16. splite — Spline 3D scene

**Effet** : charge une scène 3D interactive Spline en lazy/Suspense. Wrapper léger autour de `@splinetool/react-spline`.

**Deps externes** : `@splinetool/runtime`, `@splinetool/react-spline`.
```bash
cd /Users/erwangueganic/ui-library
bun add @splinetool/runtime @splinetool/react-spline
```

**Import** : `import { SplineScene } from "@/components/ui/splite"`

**Props** :
```ts
{
  scene: string;       // URL .splinecode (depuis spline.design, export "code")
  className?: string;
}
```

**Gotchas** :
- `"use client"` requis (déjà présent), lazy-loaded → fallback `<span class="loader">` pendant le chargement. **Définir une classe CSS `.loader`** dans ton globals (sinon le fallback est invisible).
- Lourd (runtime WebGL Spline ~chargé du CDN Spline). À réserver à une section hero, pas en multi-instances.
- La scène par défaut de la demo (`kZDDjO5HuC9GJUM2`) est un robot Spline public. Remplace par ta propre scène exportée.

**Demo** : voir `splite.demo.tsx` (Card noire + Spotlight + texte à gauche, scène 3D à droite). Nécessite `card` (shadcn → `npx shadcn add card`) et `spotlight` (ci-dessous).

---

## 17. spotlight — aceternity

**Effet** : grand spotlight SVG flou en position absolue (effet "projecteur" en haut d'une section sombre). Statique, animé via la keyframe `animate-spotlight`.

**Deps externes** : aucune (juste `cn` depuis `@/lib/utils`).

**Import** : `import { Spotlight } from "@/components/ui/spotlight"`

**Props** : `{ className?: string; fill?: string }` (couleur de l'ellipse, défaut white).

**⚠️ Requis** : la classe `animate-spotlight` n'existe pas par défaut. Ajoute la keyframe dans ta config Tailwind (ou globals CSS) :
```css
@keyframes spotlight { 0% { opacity: 0; transform: translate(-72%, -62%) scale(0.5); } 100% { opacity: 1; transform: translate(-50%, -40%) scale(1); } }
.animate-spotlight { animation: spotlight 2s ease 0.75s 1 forwards; }
```
Sinon le spotlight reste en `opacity-0` (invisible).

**Demo** : utilisé dans `splite.demo.tsx`.

---

## 18. spotlight-cursor — ibelick

**Effet** : spotlight qui **suit le curseur** dans son conteneur parent (radial gradient flou, spring framer-motion, apparaît au hover). Variante "mouse-follow" — à ne pas confondre avec l'aceternity statique ci-dessus.

> ⚠️ Renommé `spotlight-cursor` (le fichier d'origine s'appelait aussi `spotlight` et exportait aussi `Spotlight` → collision évitée). L'export reste `Spotlight`, importe-le sous alias si tu utilises les deux : `import { Spotlight as SpotlightCursor } from "@/components/ui/spotlight-cursor"`.

**Deps externes** : `framer-motion` (déjà installé).

**Props** : `{ className?: string; size?: number (défaut 200); springOptions?: SpringOptions }`.

**Note** : se place comme enfant direct d'un conteneur — il force `position: relative` + `overflow: hidden` sur le parent automatiquement.

---

## 19. scroll-expansion-hero — community

**Effet** : hero où un média (vidéo ou image) **s'agrandit au scroll/swipe** jusqu'à remplir l'écran, le titre se sépare en deux et glisse sur les côtés, puis le contenu (children) apparaît en dessous une fois le média pleinement étendu. Background image en fondu. Hijack du scroll tant que le média n'est pas étendu.

**Deps externes** : `framer-motion` (déjà installé). Utilise **`next/image`** → Next uniquement (pour Vite, remplace `<Image>` par `<img>`).

**Import** : `import ScrollExpandMedia from "@/components/ui/scroll-expansion-hero"` (export default)

**Props** :
```ts
{
  mediaType?: 'video' | 'image';   // défaut 'video'
  mediaSrc: string;                // URL vidéo (mp4 ou youtube.com) ou image
  posterSrc?: string;              // poster vidéo
  bgImageSrc: string;              // image de fond (requis)
  title?: string;                  // séparé en 1er mot / reste, glisse sur les côtés
  date?: string;
  scrollToExpand?: string;         // texte d'invite ("Scroll to expand")
  textBlend?: boolean;             // mix-blend-difference sur le titre
  children?: ReactNode;            // contenu révélé après expansion
}
```

**Gotchas** :
- **Hijack le scroll global** (`wheel`, `touchmove`, `scroll`) tant que le média n'est pas étendu → à utiliser comme **premier écran de page uniquement**, jamais en milieu de page.
- Supporte vidéo directe (mp4), embed YouTube (détection auto `youtube.com`), ou image.
- `next/image` avec domaines externes → penser à autoriser les domaines dans `next.config`.
- URLs média de la demo : ufs.sh (uploadthing) remplacées par sample MP4 Google + Unsplash.

**Demo** : voir `scroll-expansion-hero.demo.tsx` (toggle Video/Image en haut à droite).

---

## Notes d'intégration

- Les composants Remotion (marker-highlight, grid-pixelate-wipe, remocn-perspective-marquee) doivent être rendus dans un `<Player>` (`@remotion/player`) ou dans une Composition Remotion. Ils ne s'affichent pas tels quels comme composants React standards.
- `motion` (shimmer-text) est la nouvelle API de framer-motion. Les deux peuvent cohabiter.
- `curtain-theme-toggle` et `tilt-card` sont totalement standalone — aucune dep externe à part React.
