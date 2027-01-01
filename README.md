# Preetham Gowda B | Engineering portfolio

A personal engineering portfolio built with Next.js and TypeScript. It presents my projects, experience, education and technical interests through case studies and interactive, illustrative architecture walkthroughs.

[Live portfolio](https://preetham-gowda.vercel.app) · [GitHub profile](https://github.com/PreethamGowda-B) · [LinkedIn](https://www.linkedin.com/in/preetham-gowda-88393a391/) · [Professional email](mailto:preethamgowdab07@gmail.com)

## About me

I am pursuing a BE in Computer Science and Engineering (Artificial Intelligence and Machine Learning) after completing a Diploma in Computer Science and Engineering. My work focuses on full-stack development, SaaS and backend architecture, databases, and practical AI applications. I am based in Bengaluru, India.

## Featured engineering projects

| Project | Engineering focus | Source and demonstration |
| --- | --- | --- |
| SmartERP | Multi-tenant service ERP with role-specific portals, tenant-scoped data access, authentication, business workflows and AI assistance | [Frontend](https://github.com/PreethamGowda-B/SmartERP-FrontEnd) · [Backend](https://github.com/PreethamGowda-B/SmartERP-BackendEnd) · [Application](https://prozync.in) |
| DeepThread | Multi-agent research application with retrieval, research orchestration and streamed responses | [Repository](https://github.com/PreethamGowda-B/DeepThread) · [Application](https://multithreadai.vercel.app) |
| Kamadhenu Honey Farms | E-commerce site for a real beekeeping and honey-products business, including customer checkout and retailer workflows | [Repository](https://github.com/PreethamGowda-B/KamadhenuFarms) · [Store](https://kamadhenuhoneyfarms.in) |

The links above point to the separate applications; this repository contains the portfolio site, not their backend systems. Project case studies and visual architecture walkthroughs are explanatory content, not live benchmarks or production telemetry.

## What this application contains

- A responsive single-page portfolio with project case studies, an experience timeline, education, skills and contact sections.
- Interactive architecture walkthroughs, a SmartERP case study and selected project showcases.
- Keyboard command palette (`Ctrl`/`Cmd` + `K`), light and dark themes persisted in browser storage, and CSS/Canvas effects with reduced-motion handling.
- Next.js metadata, JSON-LD person markup, a sitemap and robots route.

## Architecture

```mermaid
flowchart TD
    Browser[Browser] --> Layout[Next.js App Router and root layout]
    Layout --> Page[Portfolio home page]
    Page --> Sections[Project, skills, experience and contact sections]
    Sections --> Content[Resume data and bundled case study content]
    Page --> Interactive[Client-side theme, command palette and animation components]
    Sections --> Links[External project repositories and applications]
```

This is a presentation application with client-side interactions and static project content. It does not require a database, service credentials, or the featured applications to run locally.

## Technology stack

| Layer | Technology |
| --- | --- |
| Application | Next.js 16 App Router, React 19, TypeScript 5 |
| Styling | Tailwind CSS 4, CSS custom properties |
| Interactions | Framer Motion, Lenis, Canvas/Web Audio APIs; Three.js dependency for graphics |
| Icons and utility classes | Lucide React, `clsx`, `tailwind-merge` |
| Quality checks | ESLint 9, TypeScript, Next.js production build |

Versions are from the checked-in dependency manifest and lockfile, not a claim about a deployed build.

## Project structure

```text
app/                         App Router page, layout, styles, sitemap and robots
components/
  hero/                      Interactive hero and ambient effects
  navigation/                Navigation and keyboard command palette
  projects/                  Project showcases and architecture walkthroughs
  about/ education/          Profile and education sections
  experience/ skills/        Experience and technology sections
  contact/ footer/           Contact and navigation links
  ui/                        Shared theme, motion and visual components
lib/
  resume-data.ts              Profile, project and experience content
  scroll.ts sound.ts utils.ts Client-side and shared utilities
public/                      Static assets
```

## Development

The locked Next.js release requires Node.js 20.9 or later. Use an active Node.js LTS release and npm.

```bash
git clone https://github.com/PreethamGowda-B/PreethamGowda.git
cd PreethamGowda
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The repository includes no environment template and no application-defined environment variables were found in the reviewed source. The build uses `next/font/google`; a build environment may need internet connectivity to retrieve fonts.

### Validation and production build

```bash
npm run lint
npx tsc --noEmit
npm run build
npm run start
```

The manifest provides the lint and build scripts. There is no dedicated automated test script or checked-in CI workflow in the reviewed repository. For UI changes, check desktop and mobile layouts, keyboard navigation, light/dark themes, reduced-motion preferences, contact links and the project demonstrations. Do not treat the architecture illustrations as verification of the linked systems.

### Deployment

Deploy the Next.js project using its production build (`npm run build`) and start command (`npm run start`) or a compatible Next.js hosting platform. The [public portfolio](https://preetham-gowda.vercel.app) returned HTTP 200 and displayed the expected portfolio title during review. The older URL in `lib/resume-data.ts` returned 404; reconcile that metadata base, sitemap and canonical links with the verified live URL in a separately reviewed source change. The exact deployed revision was not verified.

## Engineering notes and limitations

- Project data and metrics are maintained in `lib/resume-data.ts` and the case study components. Review them when project capabilities or public links change; illustrative numbers should not be used as measured performance statistics.
- The repository has no application API or contact submission backend. The contact UI uses a mail link.
- No license file was found; do not assume a license permits reuse.

## Author

**Preetham Gowda B** · Full-stack software engineering, SaaS and AI application development · Bengaluru, India

[GitHub](https://github.com/PreethamGowda-B) · [LinkedIn](https://www.linkedin.com/in/preetham-gowda-88393a391/)
