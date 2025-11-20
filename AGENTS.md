# AGENTS.md

## Project Overview
This is an **Astro** starter template configured for deployment on **Wasmer Edge**. The project demonstrates how to build and deploy a static Astro website using Wasmer's edge computing platform.

## Recent Changes & Updates

### Initial Project Setup (Oct 22, 2025)
**Commit:** `3b3a29b` - Initial commit

#### Project Structure Created
- **Framework**: Astro v3.5.1 with TypeScript support
- **Package Manager**: pnpm (lockfile included)
- **Deployment Target**: Wasmer Edge with static-web-server

#### Core Files & Configuration

**Build Configuration:**
- `astro.config.mjs` - Basic Astro configuration
- `package.json` - Dependencies and build scripts
- `tsconfig.json` - TypeScript configuration

**Wasmer Deployment:**
- `wasmer.toml` - Wasmer package configuration with static-web-server dependency
- `app.yaml` - Wasmer Edge app specification (kind: wasmer.io/App.v0)
- Static files served from `dist/` directory

**Source Structure:**
- `src/pages/index.astro` - Landing page with Astro + Wasmer branding
- `src/layouts/Layout.astro` - Base layout component
- `src/components/Card.astro` - Reusable card component for links
- `public/favicon.svg` - Site favicon

#### Key Features

**Development & Build:**
- `npm run dev` - Local development server on port 4321
- `npm run build` - Production build with type checking
- `npm run preview` - Preview production build locally
- `wasmer run . -- --port 3000` - Run built site via Wasmer locally

**Deployment:**
- One-command deployment: `wasmer deploy`
- Live example available at: https://astro-wasmer-starter.wasmer.app/

**Page Components:**
- Welcome page featuring Astro logo SVG with gradient
- Four documentation link cards:
  - Astro Documentation
  - Integrations marketplace
  - Theme gallery
  - Discord community

#### Technology Stack
- **Astro**: v3.5.1 (static site generator)
- **TypeScript**: v5.2.2
- **Astro Check**: v0.3.1 (type checking)
- **Wasmer**: static-web-server for edge deployment

## Development Commands

| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server (localhost:4321) |
| `npm run build` | Build production site to ./dist/ |
| `npm run preview` | Preview production build |
| `wasmer run .` | Run via Wasmer locally |
| `wasmer deploy` | Deploy to Wasmer Edge |

## Project Goals
- Provide a minimal Astro starter for Wasmer Edge deployments
- Demonstrate integration between Astro static site generation and Wasmer's edge platform
- Offer a starting point for building and deploying fast, edge-optimized websites

## Next Steps & Potential Improvements
- Add more example pages and routing demonstrations
- Integrate Astro content collections
- Add examples of framework integrations (React, Vue, Svelte)
- Implement API routes for dynamic functionality
- Add environment variable configuration examples
- Include CI/CD workflow examples

---

*This file tracks significant changes and agent-assisted development work on this project.*
*Last Updated: 2025-11-20*
