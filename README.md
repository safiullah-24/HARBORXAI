# HarborXAI marketing experience

A React, TypeScript and Vite marketing experience for Harbor, a work-in-progress self-hosted AI infrastructure and security control platform.

## Development

- Node.js 24 (see \`.nvmrc\`)
- npm

\`\`\`bash
npm install
npm run dev
npm run typecheck
npm run build
npm run preview
\`\`\`

## Motion

The marketing experience uses GSAP, ScrollTrigger and \`@gsap/react\` for the cinematic entrance, scroll-linked hero movement, pinned desktop narrative, architecture route and pointer-responsive hero composition.

The pinned narrative falls back to a stacked layout on smaller screens. All motion respects \`prefers-reduced-motion\`.

## Product accuracy

This site includes illustrative product UI and conceptual diagrams. It does not connect to Harbor's backend or represent live telemetry, active enforcement, production readiness, or security certification. Planned integrations are not described as live.

The architecture narrative reflects the intended trust boundary: the browser requests operations, while the FastAPI backend authenticates, authorizes and validates requests before using scoped adapters. Docker container isolation is not described as equivalent to VM isolation.
