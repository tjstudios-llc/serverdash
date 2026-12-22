<div align="center">
  <img src="docs/assets/serverdash-logo.png" width="148" alt="ServerDash logo" />
  <h1>ServerDash</h1>
  <p><strong>Your server. Your workspace. Your control.</strong></p>
  <p>A self-hosted command center for Linux servers, applications, containers and development workspaces.</p>
  <p>
    <img alt="Status: In development" src="https://img.shields.io/badge/Status-In%20development-2563eb?style=flat-square" />
    <img alt="Platform: Linux" src="https://img.shields.io/badge/Platform-Linux-0B1220?style=flat-square&logo=linux&logoColor=white" />
    <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
    <img alt="Self-hosted" src="https://img.shields.io/badge/Self--hosted-168BFF?style=flat-square" />
  </p>
  <p><a href="#overview">Overview</a> · <a href="#features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#getting-started">Getting started</a> · <a href="#security">Security</a> · <a href="#roadmap">Roadmap</a></p>
  <img src="docs/assets/serverdash-background.png" width="100%" alt="Dark blue server racks, Made by TJ Studios LLC." />
</div>

> [!IMPORTANT]
> ServerDash is in active development. This public repository currently contains documentation and branding; the application source and runnable deployment configuration have not yet been verified as published. The development features below describe previously reported work and planned functionality, not a production-ready release.

## Overview

ServerDash brings infrastructure management and software development together in one dashboard. Designed for self-hosted Linux environments, it aims to make everyday server operations accessible without giving every user unrestricted access to the host.

The project is intended to work with **TJ Studios Core Services** for reusable application registration, API keys and platform integrations.

## Features

| Capability | Description | Development status |
| :--- | :--- | :--- |
| Server monitoring | Host health, resource metrics and server overview | Previously reported |
| Docker management | Container and infrastructure management views | Previously reported |
| Application registry | Register and remove applications | Previously reported |
| API keys | Core Services integration; creation and revocation | Previously reported* |
| Logs and settings | Initial dashboard views | Initial implementation reported |
| Code editor and workspaces | Project editing, terminals and isolated development | In development |
| Linux account management | Account selector, PAM authentication, users and groups | Planned |
| Access management | Administrator-only role, permission and session management | Planned |
| Private previews | Random HTTPS URLs protected by ownership and session checks | Planned |
| Application lifecycle | Runtime, deployment, unified logs and sandbox isolation | Planned |

\* Existing API-key creation/revocation was previously reported; full scope editing and enforcement must still be verified.

## Architecture

```mermaid
flowchart TD
    U["Authenticated user"] --> D["ServerDash dashboard"]
    D --> A["ServerDash agent"]
    D --> C["TJ Studios Core Services"]
    D --> P[("PostgreSQL")]
    D -. "Optional cache and sessions" .-> R[("Redis")]
    A --> H["Linux host"]
    A --> K["Docker workloads"]
    A -. "Planned" .-> L["Restricted account helper"]
    A -. "Planned" .-> T["Staging environment"]
    T -. "Planned" .-> G["Authenticated preview gateway"]
    G -. "Planned" .-> Q["Cloudflare Quick Tunnel"]
    classDef main fill:#163454,stroke:#168bff,color:white;
    class D,A main;
```

Solid connections describe the intended core service design. Dashed connections identify optional or planned integrations; the diagram is not a verified deployment inventory. The dashboard should run without root privileges, and sensitive host operations should pass through the authorized agent or narrowly scoped helper.

### Technology stack

| Layer | Technology |
| :--- | :--- |
| Dashboard | Next.js, Tailwind CSS, responsive dark interface |
| Backend and agent | Node.js and existing workspace packages |
| Persistence | PostgreSQL; Prisma where configured |
| Cache and sessions | Redis, if enabled |
| Runtime | Docker and Docker Compose v2 |
| Networking | Nginx Proxy Manager or Cloudflare, as configured |
| Host | Linux, including Ubuntu on WSL 2 |

## Getting started

### 1. Requirements

- A Linux development host (Ubuntu 24.04 LTS / WSL 2 is the existing development environment).
- A Node.js version compatible with the application’s package manifest.
- The package manager and lockfile specified by the application source.
- Docker Engine and Compose v2 when container workflows are enabled.
- A development PostgreSQL instance and optional Redis, as required by current configuration.

### 2. Get the project

The public repository can currently be cloned for its branding and documentation:

```bash
git clone https://github.com/tjstudios-llc/serverdash.git
cd serverdash
```

> [!NOTE]
> Cloning the current public repository is not yet sufficient to launch ServerDash. If you already have the development checkout, run the remaining steps from its actual source directory. Do not overwrite a local checkout with the documentation-only clone.

### 3. Check the local development environment

```bash
node --version
npm --version
docker --version
docker compose version
ls -la package.json *lock* .nvmrc .node-version 2>/dev/null || true
```

Inspect the manifest’s `engines`, `packageManager`, `workspaces` and `scripts` declarations. Install the runtime and package manager required by those declarations. If the manifest is missing, locate the actual source root rather than creating a replacement manifest.

### 4. Install dependencies

Choose the command that matches the existing lockfile:

| Existing lockfile | Installation command |
| :--- | :--- |
| `package-lock.json` | `npm ci` |
| `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| `yarn.lock` (modern Yarn) | `yarn install --immutable` |
| `yarn.lock` (Yarn Classic) | `yarn install --frozen-lockfile` |

Do not generate a new lockfile or switch package managers without reviewing the current project.

### 5. Configure environment variables

Find available environment templates without printing secrets:

```bash
find . -name node_modules -prune -o -name .git -prune -o \
  -name .next -prune -o \( -name '.env.example' -o -name '.env.sample' \) -print
```

If the source includes a root `.env.example` and no `.env` exists, copy it safely:

```bash
if [ -f .env.example ] && [ ! -e .env ]; then
  (umask 077; cp .env.example .env)
fi
```

| Configuration area | Required information |
| :--- | :--- |
| Dashboard | Listen address, port, origin and authentication settings |
| Agent | Internal connection, credentials and permitted workspaces |
| Database | Development PostgreSQL connection and migration target |
| Core Services | Internal endpoint and scoped credentials |
| Redis | Development connection, if enabled |
| Preview gateway | Staging configuration, session expiry and resource limits (planned) |

Use the variable names defined by the actual application templates. Keep real credentials out of Git and use separate development and production credentials.

### 6. Start development services

Review the scripts declared by each workspace:

```bash
npm run
```

If the existing npm project provides a root `dev` script, start it with:

```bash
npm run dev
```

If the dashboard and agent have separate scripts, run the commands declared by their respective manifests in separate terminals. Use the equivalent package-manager commands for non-npm projects. Prepare development databases and apply only the reviewed migration procedure before using database-backed features.

| Service | Previously discussed default |
| :--- | :--- |
| Dashboard | `http://localhost:3000` |
| Agent | Port `8787` (internal only) |

Check the actual configured addresses and ready messages before opening the dashboard.

### 7. Build and verify

For an npm workspace that provides these scripts:

```bash
npm run lint
npm test
npm run build
```

Run the corresponding checks for all required packages and verify authentication, agent connectivity and application-management authorization before deployment.

## Docker deployment

The last recorded development checkout did not have completed Docker deployment definitions. Confirm that the Dockerfiles and Compose files exist, are nonempty, and reflect the current source before starting containers.

Validate using the actual deployment configuration:

```bash
docker compose config --quiet
```

Once the development stack, volumes, ports, environment files and resource limits are reviewed:

```bash
docker compose up -d --build
docker compose ps
docker compose logs --tail=100
```

To stop the verified development stack without deleting volumes:

```bash
docker compose stop
```

A separate staging environment is recommended for test workloads. Transfer only approved source files; exclude real environment files, secrets, live data, caches and build output. Start with one workload at a time on low-memory servers.

## Private previews

**Planned:** ServerDash will offer application previews accessible through the code editor, using temporary, randomly generated Cloudflare Quick Tunnel URLs.

```mermaid
sequenceDiagram
    actor User
    participant SD as ServerDash
    participant S as Staging agent
    participant G as Preview gateway
    participant CF as Cloudflare
    User->>SD: Start test environment
    SD->>S: Start isolated workload
    S->>G: Register healthy application
    G->>CF: Establish Quick Tunnel
    SD-->>User: Display authorized preview
    User->>CF: Request preview
    CF->>G: Forward HTTPS request
    G->>G: Validate owner and active session
    G->>S: Proxy authorized request
    S-->>G: Application response
    G-->>CF: Authorized response
    CF-->>User: Display preview
```

- Random URLs identify a preview; they do not authenticate a user.
- Each HTTP request and WebSocket upgrade must be authorized.
- Preview applications must use a browser origin separate from the dashboard.
- Stop or expire a preview to revoke its session and terminate the tunnel.
- Quick Tunnels are for development and do not support Server-Sent Events.

## Security

> [!WARNING]
> ServerDash is designed to manage sensitive infrastructure. Do not expose the dashboard, agent, Docker socket, or test services publicly without the appropriate authentication and network protections.

- **Account administration:** Only authorized administrators may manage Linux users, groups and roles. Exclude root and service accounts from normal dashboard login; protect account enumeration.
- **Least privilege:** Run dashboard processes as unprivileged users. Use a narrow host helper for validated privileged operations.
- **Workload isolation:** Enforce OS-level file permissions, container restrictions and workspace ownership. Do not grant ordinary users direct access to root-equivalent Docker privileges.
- **Credentials:** Keep secrets out of repositories and logs. Never copy Linux password hashes into the dashboard database.
- **Sessions and audit:** Revoke expired sessions, record privileged changes, and maintain a tested recovery administrator.
- **Private previews:** Fail closed on unauthorized, expired, revoked or cross-user access.

## Troubleshooting

| Problem | What to check |
| :--- | :--- |
| Source files not found | Ensure you are in the actual application checkout, not the documentation-only repository. |
| Dependency installation fails | Verify the Node.js version, package manager, lockfile and workspace root. |
| Dashboard fails to start | Review declared scripts, configuration, logs and port conflicts. |
| Agent disconnected | Check internal networking, agent status and authentication. |
| Database errors | Verify the development database target and migration status; do not reset existing data. |
| Docker unavailable | Check daemon health and authorized deployment configuration; do not expose the socket. |
| Preview accessible without authorization | Disable the preview feature and investigate the authorization failure. |
| Staging host out of memory | Reduce concurrency and stop unused workloads. |

## Roadmap

- [ ] Publish and verify the full application source and development setup.
- [ ] Expand application lifecycle management and unified logs.
- [ ] Complete Linux account discovery, PAM sign-in and administration.
- [ ] Implement granular roles, permissions and audit controls.
- [ ] Finish isolated workspaces and private preview lifecycle.
- [ ] Complete Docker deployment definitions and test staging deployments.
- [ ] Verify security controls before a production release.

## Branding

| Asset | Purpose |
| :--- | :--- |
| [ServerDash logo](docs/assets/serverdash-logo.png) | Transparent app mark, sidebar and favicon source |
| [ServerDash background](docs/assets/serverdash-background.png) | Dark login screen and documentation wallpaper |

The visual identity uses electric blue (`#168BFF`), cyan (`#00D4FF`), dark navy (`#0B1220`) and white (`#F1F5F9`). Keep the logo free of attribution text, and preserve the required credit on the background.

---

<div align="center">
  <img src="docs/assets/serverdash-logo.png" width="64" alt="ServerDash" />
  <p><strong>Made by TJ Studios LLC.</strong></p>
  <p><a href="https://github.com/tjstudios-llc/serverdash/issues">Report an issue</a> · <a href="https://github.com/tjstudios-llc">TJ Studios on GitHub</a></p>
</div>
