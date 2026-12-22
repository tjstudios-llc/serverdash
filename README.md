# ServerDash

<!-- Place the generated branding assets in the paths below, then uncomment.
<p align="center"><img src="docs/assets/serverdash-logo.png" alt="ServerDash logo" width="120"></p>
<p align="center"><img src="docs/assets/serverdash-background.png" alt="ServerDash background"></p>
-->

Your server. Your workspace. Your control.

ServerDash is a self-hosted server administration and development dashboard from TJ Studios. It brings server health, applications, containers, project files, development tools, and management workflows into a single interface.

Development status: This is a setup guide for the existing local project, not a verified release installation script. Commands that depend on the repository's current scripts or configuration must be confirmed against its checkout before use. The proposed Linux account administration and private previews are in development and are not assumed to be available.

## Contents

•	Features
•	Architecture
•	Requirements
•	Local setup
•	Configuration
•	Docker and staging
•	Security
•	Troubleshooting
•	Branding

## Features

Previously implemented or reported in development:

•	Dashboard navigation, server health, metrics, and Docker management.
•	Registered application management and application deletion.
•	Integration with TJ Studios Core Services and API-key creation/revocation.
•	Initial sandbox, logs, and settings views.

Planned or being developed:

•	Linux user discovery and PAM-based login for eligible, enrolled accounts.
•	Administrator-only user, group, role, permission, and session management.
•	Isolated development workspaces, code editor, terminal, and private previews.
•	Random Cloudflare Quick Tunnel URLs behind an owner-authorized preview gateway.
•	Full application lifecycle, unified logs, and expanded audit controls.

Feature availability must be checked in the current checkout.

## Architecture

flowchart TD
    U[Authenticated user] --> D[ServerDash dashboard]
    D --> A[ServerDash agent]
    D --> C[TJ Studios Core Services]
    D --> P[(PostgreSQL)]
    D -. optional sessions and cache .-> R[(Redis)]
    A --> H[Linux host]
    A --> K[Docker workloads]
    A -. planned restricted operations .-> L[Linux account helper]
    A -. planned staging connection .-> T[tjstudios-test]
    T -. planned .-> G[Authenticated preview gateway]
    G -. planned .-> Q[Cloudflare Quick Tunnel]

The account helper and preview gateway are proposed components. The dashboard stays unprivileged; host operations go through an authenticated, authorized agent.

## Requirements

Component	Requirement
Main host	Ubuntu 24.04 LTS on WSL 2 (existing setup)
Runtime	Node.js version required by the checkout
Package manager	Use the repository's existing lockfile and packageManager declaration
Database	PostgreSQL, as required by current configuration
Containers	Docker Engine and Docker Compose v2 for container workflows
Optional	Redis, if enabled by Core Services or the dashboard
Staging	Debian 13 test host; 1 vCPU, 2 GB RAM, 10 GB disk

The previously discussed dashboard and agent ports are 3000 and 8787, respectively. Check current environment settings and port bindings before relying on these defaults.

For the limited staging host, start with one workload at a time; build on a stronger machine if necessary.

## Local setup

1. Open the existing project

On the Ubuntu development server:

cd /home/tjstudios/server-dashboard
pwd
ls -la

This was the previously recorded local checkout location. If moved, use the actual directory. No public or remote Git checkout was verified, so do not clone an assumed GitHub URL.

2. Check the runtime and package manager

node --version
npm --version
docker --version
docker compose version

Run the Docker commands only if Docker is installed. Inspect project declarations before selecting a Node.js version or installing dependencies:

ls -la package.json *lock* .nvmrc .node-version 2>/dev/null || true
node -e 'const p=require("./package.json"); console.log({engines:p.engines,packageManager:p.packageManager,workspaces:p.workspaces,scripts:p.scripts})'

If the project root has no package.json, locate the actual workspace/package root using the existing project structure. Do not create a replacement manifest.

3. Install dependencies

Select one command according to the lockfile and declared package-manager version. Use that version of the package manager.

Existing lockfile	Command
package-lock.json	npm ci
pnpm-lock.yaml	pnpm install --frozen-lockfile
Yarn modern (Berry)	yarn install --immutable
Yarn classic	yarn install --frozen-lockfile

If there is no lockfile, inspect and follow the project's documented setup instead of guessing. Do not regenerate or replace a lockfile unnecessarily.

4. Configure local environment

Locate the project's environment templates without printing any credentials:

find . -name node_modules -prune -o -name .git -prune -o \
  -name .next -prune -o \( -name '.env.example' -o -name '.env.sample' \) -print

Copy the appropriate example to the location expected by that component, only if a local environment file does not already exist. For example, if a root .env.example exists and no .env exists:

if [ -f .env.example ] && [ ! -e .env ]; then
  (umask 077; cp .env.example .env)
fi

Fill in the required values using staging/development credentials. Keep production credentials out of this environment.

5. Database and service preparation

Check current package scripts and database schema:

find . -name node_modules -prune -o -name .git -prune -o \
  -name .next -prune -o -name schema.prisma -print
npm run

If the checkout uses pnpm or Yarn, use its equivalent script-listing command. Follow the existing migration procedure against the development database only. Inspect the database target and back up data before applying changes. Never run destructive reset commands against an existing database.

Start any required development PostgreSQL or Redis instance using the project's verified deployment definitions.

6. Start development services

Use the scripts listed in the actual manifests. If the repository uses npm and actually provides a root dev script, run:

npm run dev

If dashboard and agent are launched separately, open separate terminals and run their declared workspace scripts. The exact workspace names and commands must be checked in package.json rather than assumed.

Once the dashboard reports its ready URL, open it in the browser. The earlier anticipated local URL is http://localhost:3000; use the actual reported port and network configuration.

Verify dashboard access, agent connectivity, application inventory, and authentication before enabling additional features.

7. Build and test

Run scripts only if the relevant manifest declares them. For an npm project with these scripts, typical checks are:

npm run lint
npm test
npm run build

Execute the checks for every required workspace as declared by the project. Review output for failures; do not treat a running development server as proof of a successful production build.

## Configuration

Use the exact names in the checkout's environment templates. This guide does not introduce assumed environment variable names.

Configuration area	What to configure
Dashboard	Bind address, port, public origin, authentication/session settings
Agent	Internal address, credentials, permitted workspaces and operations
Database	Development connection URL and migration target
Core Services	Internal service URL and scoped API credentials
Redis (if enabled)	Development connection and session/queue configuration
Preview service (planned)	Staging agent address, restricted gateway, expiration and resource limits

Store secrets in protected environment files or a suitable secret manager. Never include real .env files, credentials, database dumps, or logs containing sensitive information in Git.

## Docker and staging

The last recorded checkout had unfinished or empty Docker deployment definitions. Do not assume that Docker Compose deployment is ready.

Before using Compose:

1.	Verify that the relevant Dockerfiles and Compose definitions exist and are nonempty.
2.	Confirm that services, health checks, resource limits, network bindings, volumes and environment files match the current application.
3.	Validate configuration without printing resolved secrets:

docker compose config --quiet
4.	Only after reviewing the configuration and confirming that it targets the intended development environment, start the verified stack:

docker compose up -d --build
docker compose ps
5.	Inspect service logs and health checks. To stop a verified test stack, use docker compose stop. Avoid volume-deletion options unless intentionally removing disposable test data.

## Separate staging host

tjstudios-test is the proposed staging target for preview applications, not an automatic replacement for the main WSL installation. Transfer only the approved source files. Exclude real .env files, secrets, live data, dependency and build directories, caches, live Core Services and Ollama.

Use separate staging credentials, avoid privileged containers and direct Docker socket exposure to development workloads, and verify resources before running applications.

## Private previews (planned)

The intended flow is:

1.	An authenticated ServerDash user starts an isolated application.
2.	The staging agent waits for application readiness.
3.	Cloudflare Quick Tunnel exposes a random HTTPS hostname pointing to an authenticated gateway, never directly to the workload.
4.	The gateway authorizes every request and WebSocket upgrade against the owner and current preview session.
5.	The preview is shown in a separate-origin editor panel.
6.	Stopping the environment revokes access and cleans up the tunnel and workload.

Random hostnames do not provide authentication. The implementation must fail closed and test direct URL access, other-user access, expiration, revocation, and browser embedding restrictions before being enabled. Quick Tunnels are a development-only option and do not support SSE.

See Cloudflare Quick Tunnels for official usage and restrictions.

## Security

•	Keep the dashboard, staging gateway and agent authenticated; scope privileges to the required resources.
•	Only administrators may create users, manage groups, configure roles or change permissions.
•	Exclude root and service accounts from normal dashboard login.
•	Restrict login dropdown enumeration to trusted networks or access-controlled deployments.
•	Do not copy host password hashes into the dashboard database.
•	Do not run the dashboard as root or grant broad passwordless sudo.
•	Use validated, narrowly scoped host-side operations for privileged Linux management.
•	Do not grant ordinary users direct access to the Docker socket or root-equivalent groups.
•	Apply OS-level workspace permissions and container isolation in addition to dashboard authorization.
•	Protect credentials, revoke expired sessions, and log privileged operations without logging secrets.
•	Maintain a recovery administrator and a tested recovery procedure before changing account policies.

## Troubleshooting

Symptom	Checks
Missing project directory	Confirm the actual WSL checkout path.
Dependency installation fails	Confirm Node.js and package-manager versions, lockfile and workspace root.
Dashboard won't start	Inspect declared scripts, logs, environment settings and port conflicts.
Agent unavailable	Check the agent bind address, service health, authentication and internal connectivity.
Database errors	Verify the development connection and schema migration state without resetting data.
Docker unavailable	Check daemon access and deployment configuration; never work around access restrictions by exposing the socket.
Preview opens without login	Disable the preview feature; treat this as an authorization failure.
Staging out of memory	Stop unneeded workloads and reduce concurrency.

## Branding

The ServerDash brand uses electric blue, cyan highlights and a deep dark-navy developer-focused theme.

Place the separately generated assets in the project:

docs/assets/
  serverdash-logo.png
  serverdash-background.png

Use the logo without attribution text as an app mark or favicon source. Use the background for the sign-in screen, documentation banner, or desktop presentation. Keep the required credit visible: Made by TJ Studios LLC.

The commented image tags at the top of this README can be enabled once the actual files are placed at those paths. Choose application-specific asset paths if needed and update the references accordingly.

## Maintainer

TJ Studios

Made by TJ Studios LLC.