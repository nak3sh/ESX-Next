# ESX Next

A TypeScript workspace for FiveM (GTA V), split into two independently built resources:

| Package | Purpose |
| --- | --- |
| [Core](packages/core) | Server infrastructure including commands, decorators and task scheduling. |
| [Bridge](packages/bridge) | Integration scaffold with separate client and server entries. |

## Build locally

Use Node.js 16 or newer and Yarn Classic. Install and build each package separately:

```sh
(cd packages/core && yarn install --frozen-lockfile && yarn build)
(cd packages/bridge && yarn install --frozen-lockfile && yarn build)
```

The build type-checks both sides and bundles them with esbuild. Each FiveM resource loads `dist/client.js` and `dist/server.js`. For watch mode, run `yarn dev` in the package you are editing.

## Run in FiveM

Put a built package directory under your development server's `resources/` folder, keeping its `fxmanifest.lua` and `dist/` together. Add `ensure <resource-folder>` in the server configuration, using the actual folder name. Check the client and server consoles before deploying. The bridge is a scaffold, not a drop-in integration for every ESX resource.

See [LICENSE](LICENSE) for repository licensing.
