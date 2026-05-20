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

## Notes d'intégration

- Les composants Remotion (marker-highlight, grid-pixelate-wipe, remocn-perspective-marquee) doivent être rendus dans un `<Player>` (`@remotion/player`) ou dans une Composition Remotion. Ils ne s'affichent pas tels quels comme composants React standards.
- `motion` (shimmer-text) est la nouvelle API de framer-motion. Les deux peuvent cohabiter.
- `curtain-theme-toggle` et `tilt-card` sont totalement standalone — aucune dep externe à part React.
