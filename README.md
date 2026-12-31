# JB³ SuperAgents — Base44 Agent Builder

**A Base44-connected React application for exploring agent management and related workflows.**

## What is in this repository

The frontend uses React, Vite and the Base44 SDK. The application routes found in `src/App.jsx` include:

- Dashboard (`/`)
- Repository Explorer (`/repos`)
- VoiceGrid (`/voicegrid`)
- Sync Overview and Verification (`/sync`, `/verify`)
- Agent Cleanup (`/cleanup`)

Authentication gating is present in the application shell. The existence of these routes does **not** verify that every external integration or workflow is operational.

## Run locally

Prerequisites: Node.js and npm; access to the appropriate Base44 application configuration.

```bash
npm install
```

Create a local `.env.local` file using the correct values for your own Base44 instance:

```dotenv
VITE_BASE44_APP_ID=your_app_id
VITE_BASE44_APP_BASE_URL=https://your-app.base44.app
```

Then:

```bash
npm run dev
```

Available package scripts include `build`, `lint`, `typecheck` and `preview`. These scripts have not been run as part of this documentation update.

Changes pushed to this connected repository may be reflected in the Base44 Builder. Review your publishing workflow before modifying the application.

## Related repositories

- [SuperAgents demo configuration library](https://github.com/JB3Ai/JB3ai_SuperAgents) — sample agent identity and settings files.
- [Nexus Command Centre](https://github.com/JB3Ai/JB3_Base44_AgentBuilder) — separate React/FastAPI dashboard prototype.

These projects share a SuperAgents concept; direct runtime integration has not been established.

## Status

**Development / integration verification pending.** The repository's routes and dependencies are documented, not certified as production-ready.

## Resources

- [Base44 GitHub integration guide](https://docs.base44.com/Integrations/Using-GitHub)
- [Base44 support](https://app.base44.com/support)
- [JB³ portfolio](https://github.com/JB3Ai/JB3Ai)
