# Dependency maintenance

The root package.json manages npm workspaces for the client and server.
Use Node.js 20 or 22 and npm 10+ for local validation.

## Safe update workflow

```sh
npm ci
npm audit
npm audit --omit=dev
npm outdated
npm test
npm run build
docker compose build
```

Prefer targeted updates with `npm update` / `npm install -D <package>@<version>`,
then commit **both** the changed manifest(s) and `package-lock.json`.
Run `npm ci` before building Docker images. Inspect major version release notes
before updating Vite, Vitest, the React plugin or Tailwind; a forced audit fix
may introduce breaking changes. If the audit still reports vulnerabilities,
keep the PR open and link the report.

## Removed uuid dependency

The server uses `randomUUID` from Node.js `crypto` directly; the client
uses `crypto.randomUUID()`. The unreferenced `uuid@10` and `@types/uuid`
dependencies were removed from the server workspace and npm lockfile.

## esbuild install-script warning

Some npm clients or security configurations block package lifecycle scripts.
The two reported esbuild versions are installed transitively by Vite and tsx.
**Do not blindly approve scripts**. Inspect the exact installed packages and
their scripts first with `npm install-scripts ls` if supported by your npm
distribution. A blocked `esbuild` postinstall may leave an unusable platform
binary, so validate `npm run build` and `npm test` before deployment.

For ordinary npm, prefer verified integrity-checked `npm ci` with the committed
lockfile and trusted dependencies. Node and npm versions should match the CI
matrix. The CI workflow checks production vulnerabilities at high severity or
higher and reports full development-dependency findings separately. Informational
audit failures are **not** evidence that those issues were fixed.

## Offline builds

A cold npm install cannot work entirely offline unless the npm cache already
contains all locked tarballs. To build after preloading a trusted npm cache:

```sh
npm ci --offline
npm test
npm run build
```

For Docker, ensure the builder has cached base images and npm packages;
the current Dockerfiles call `npm ci` inside the image and therefore need
network access on a fresh build.
