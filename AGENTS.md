# BlueBubbles Server – Agent Guide

This document provides context for AI agents and developers working on the BlueBubbles Server project.

## Project Overview

BlueBubbles Server is an Electron-based macOS application that forwards iMessages to and from Android devices via the BlueBubbles app. It reads from the macOS iMessage database, manages connections (ngrok, Cloudflare, zrok), and communicates with clients over Socket.IO and Firebase Cloud Messaging (FCM).

**Key constraints:**
- **macOS only** – Requires macOS for iMessage database access and native integrations
- **Node.js 20.11.x** – See `devEngines` in root `package.json`
- **npm workspaces** – Use npm (not Yarn) for installs; Yarn may cause build errors

## Repository Structure

```
bluebubbles-server-master/
├── packages/
│   ├── server/          # Electron main process + backend
│   └── ui/              # React frontend (renderer)
├── macos/               # macOS database samples (Messages, CallHistory, FindMy)
└── package.json         # Root workspace config
```

## Packages

### `packages/server` (@bluebubbles/server)

Electron main process and backend. Uses Webpack for bundling.

**Path aliases (webpack):**
- `@server` → `packages/server/src/server`
- `@windows` → `packages/server/src/windows`
- `@trays` → `packages/server/src/trays`

**Important directories:**
- `src/server/index.ts` – Main entry point; manages ngrok, config DB, Socket.IO, IPC
- `src/server/api/` – Interfaces, serializers, Apple Scripts, Private API
- `src/server/databases/` – iMessage, FindMy, server config, notification center
- `src/server/services/` – FCM, IPC, proxy (ngrok/Cloudflare/zrok), webhooks, etc.
- `src/server/api/privateApi/` – Private API for sending messages, FaceTime, Find My
- `src/windows/` – Electron windows (App, Firebase OAuth, Contacts OAuth)
- `src/trays/` – System tray

**Key dependencies:** TypeORM, better-sqlite3, Socket.IO, Firebase Admin, Koa, node-mac-permissions, node-mac-contacts, Electron

### `packages/ui` (@bluebubbles/ui)

React 18 frontend using Chakra UI, Redux Toolkit, react-app-rewired.

**Structure:**
- `src/app/` – App entry, store, hooks, slices, actions, layouts, components
- `src/app/layouts/` – Page layouts (home, settings, devices, contacts, etc.)
- `src/app/components/` – Reusable UI (modals, fields, tables, stats)
- `src/app/utils/` – IpcUtils (IPC calls), ToastUtils, FcmUtils, etc.

**Key dependencies:** React, Chakra UI, Redux Toolkit, react-router-dom, framer-motion, react-icons

## Communication

### IPC (Renderer ↔ Main)

The UI talks to the server via Electron IPC. Handlers are in `packages/server/src/server/services/ipcService/index.ts`.

**Common IPC channels:** `get-config`, `set-config`, `get-devices`, `get-webhooks`, `get-contacts`, `check-permissions`, `hot-restart`, `get-chats`, `get-scheduled-messages`, etc.

**Usage:** `packages/ui/src/app/utils/IpcUtils.ts` – functions like `getConfig()`, `getDevices()` that call `ipcRenderer.invoke()`.

### Socket.IO

External clients (e.g. Android app) connect via Socket.IO. Handlers live in the server package. See README for events like `add-fcm-device`, `get-chats`, `get-chat-messages`, `send-message`, etc.

## Databases

- **Config DB:** better-sqlite3 at `~/Library/Application Support/bluebubbles-server/config.sqlite` (TypeORM)
- **iMessage DB:** Read-only access to macOS Messages database via TypeORM entities in `packages/server/src/server/databases/imessage/`
- **FindMy DB:** `packages/server/src/server/databases/findmy/`

**iMessage entities:** `Message`, `Chat`, `Handle`, `Attachment` in `packages/server/src/server/databases/imessage/entity/`

## Response Format

All API responses use this shape:

```typescript
{
  status: 200 | 201 | 400 | 401 | 403 | 404 | 500;
  message: string;
  error?: Error;
  data?: ResponseData;
}
```

Types like `MessageResponse`, `ChatResponse`, `HandleResponse`, `AttachmentResponse` are in `packages/server/src/server/types.ts` and related interfaces.

## Development

```bash
# Install
npm install

# Run dev (UI + server)
npm run start

# Build for release
npm run build
```

**macOS 10.x:** If builds fail, downgrade `node-mac-permissions` in `packages/server`:
```bash
cd packages/server && npm install node-mac-permissions@2.2.0
```

## Code Style

- **TypeScript** – Strict mode, no implicit any
- **Linting:** ESLint + Prettier (see `packages/server/.prettierrc`, `packages/ui`)
- **Conventions:** Follow TypeScript and React best practices per CONTRIBUTING.md
- **Path aliases:** Use `@server`, `@windows`, `@trays` in server code

## Testing & Debugging

- Server logs: `electron-log` (check app data directory)
- UI runs in Electron renderer; `BROWSER=none` for `npm run start`
- Private API requires helper bundle; see `appResources/private-api/` and Private API settings in UI

## External Resources

- [BlueBubbles Server GitHub](https://github.com/BlueBubblesApp/BlueBubbles-Server)
- [BlueBubbles Homepage](https://www.bluebubbles.app)
- CONTRIBUTING.md – Forking, branching, PR process
- README.md – Architecture, response types, socket handlers
