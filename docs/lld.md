# Portfolio: Low-Level Design

Source layout, content model and rendering. For the big picture see the [High-Level Design](hld.md).

## 1. Source layout

| Path | Role |
|---|---|
| `app/layout.tsx` | Root layout: Inter font, favicon, metadata (title "Tushar Bhardwaj"), `ThemeProvider` (dark by default) |
| `app/provider.tsx` | Wraps `next-themes` |
| `app/page.tsx` | Composes the sections in order |
| `components/*.tsx` | One component per page section |
| `components/ui/*.tsx` | Animated building blocks used by the sections |
| `data/index.ts` | All site content as typed arrays |
| `hooks/use-outside-click.ts` | Closes expanded cards and modals on outside click |
| `utils/cn.ts` | `clsx` + `tailwind-merge` class helper |
| `next.config.mjs` | Allowed remote image domains |
| `.github/workflows/nextjs.yml` | Build and deploy workflow |

## 2. Content model

```mermaid
classDiagram
  class data {
    navItems[]
    gridItems[]
    projects[]
    articles[]
    testimonials[]
    companies[]
    workExperience[]
    socialMedia[]
    codingProfiles[]
    interviewPlaybooks[]
    catPhrases[]
    catQuestions[]
  }
  class Project {
    id: number
    title: string
    des: string
    img: string
    iconLists: string[]
    link: string
  }
  class NavItem {
    name: string
    link: string
  }
  data --> Project : projects
  data --> NavItem : navItems
```

To add a project, append an object to `projects` with an image in `public/` and tech icons for `iconLists`. Sections read their arrays directly from `@/data`.

## 3. Component tree

```mermaid
flowchart TB
  Layout[RootLayout + ThemeProvider] --> Page[Home page]
  Page --> NavbarWrapper --> ResizableNavbar
  Page --> Hero --> Spotlight & MagicButton
  Page --> Grid --> BentoGrid --> GridGlobe
  GridGlobe -->|next/dynamic, client only| Globe
  Page --> Experience --> Timeline & LinkPreview
  Page --> RecentProjects --> Card3D[3D card] & MovingBorder
  Page --> CodingProfiles --> Compare
  Page --> Articles --> DraggableCard
  Page --> InterviewPlaybooks --> BookFlip
  Page --> Footer --> MagicButton2[MagicButton] & LayoutTextFlip
  Page --> MemeCat
```

## 4. MemeCat behavior

```mermaid
stateDiagram-v2
  [*] --> falling: page load
  falling --> walking: lands
  walking --> sitting: reaches its spot
  sitting --> walking: rests, then roams again
  walking --> waiting: mouse hover
  sitting --> waiting: mouse hover
  waiting --> walking: mouse leaves
  walking --> QnA: click
  sitting --> QnA: click
  waiting --> QnA: click
  QnA --> walking: modal closed
```

The cat falls in on load, then roams using Framer Motion `useAnimation`. Every 7 seconds, while walking or sitting, it shows a random line from `catPhrases` in a bubble for 3 seconds. Clicking it opens a modal of expandable `catQuestions` (question + answer). Hover and modal flags are kept in refs so timers and animation callbacks always read the latest value.

## 5. Rendering notes

| Concern | Approach |
|---|---|
| 3D globe | Loaded only in the browser through `next/dynamic` to keep the server render light |
| Remote images | Only from `api.microlink.io`, `assets.aceternity.com` and `images.unsplash.com` |
| Theme | `class`-based dark mode with system support, transitions disabled on switch |
| Removed sections | `Clients` / testimonials components remain in the codebase but are not mounted |

## 6. Configuration

No environment variables are required to run the site locally:

```bash
npm install
npm run dev
```
