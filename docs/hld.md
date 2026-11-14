# Portfolio: High-Level Design

My personal portfolio: an interactive, single-page showcase of experience, projects, articles, coding profiles and interview playbooks. Live at [tushar.minianon.in](https://tushar.minianon.in). For code-level detail see the [Low-Level Design](lld.md).

## 1. System context

```mermaid
flowchart LR
  V([Visitor / recruiter]) -->|browser| Site[Portfolio<br/>Next.js]
  Site -->|link previews| ML[Microlink API]
  Site -->|images| IMG[Unsplash / Aceternity CDNs]
  Site -->|outbound links| P[Projects, articles,<br/>coding profiles, socials]
  Repo[GitHub repo] -->|build + deploy| Host[Hosting]
  Host --> Site
```

The site is static content rendered by Next.js. There is no backend or database: all content lives in one typed data file, so updating the portfolio means editing data, not components.

## 2. Page structure

```mermaid
flowchart TB
  Nav[Floating navbar] --> Hero
  Hero --> Grid[About bento grid<br/>globe, tech stack, contact]
  Grid --> Exp[Experience timeline]
  Exp --> Proj[Recent projects<br/>3D cards]
  Proj --> Code[Coding profiles]
  Code --> Art[Articles<br/>draggable cards]
  Art --> Play[Interview playbooks<br/>book flip]
  Play --> Foot[Footer + socials]
  Cat[MemeCat<br/>floating easter egg] -.-> Hero
```

## 3. Components

| Component | Responsibility |
|---|---|
| `Hero` | Name, headline, spotlight effect, call to action |
| `Grid` | Bento grid with an interactive 3D globe and quick facts |
| `Experience` | Work history timeline |
| `RecentProjects` | Project cards with tech icons and live links |
| `CodingProfiles` | Links to competitive programming and developer profiles |
| `Articles` | Published articles as draggable cards |
| `InterviewPlaybooks` | Interview-prep resources |
| `MemeCat` | Animated cat that wanders the page and shows phrases and questions |
| `components/ui/*` | Reusable animated UI (3D card, globe, timeline, floating dock, moving borders, spotlight…) |
| `data/index.ts` | All content: nav items, grid items, projects, articles, experience, socials, profiles, playbooks, cat lines |

## 4. Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 14 (App Router) + React + TypeScript |
| Styling | Tailwind CSS, `tailwind-merge`, `clsx`, dark theme via `next-themes` |
| Motion and 3D | Framer Motion, Three.js with React Three Fiber / Drei, three-globe, Lottie |
| Icons | React Icons, Tabler Icons |
| CI | GitHub Actions workflow for building and deploying the Next.js site |

## 5. Quality attributes

| Attribute | Approach |
|---|---|
| Easy updates | Content separated from layout in `data/index.ts` |
| Performance | Heavy 3D globe loaded with `next/dynamic` (client-only, lazy) |
| First impression | Animated hero, 3D and motion effects, dark theme by default |
| Reliability | Static rendering; no runtime services to fail except optional link previews |
