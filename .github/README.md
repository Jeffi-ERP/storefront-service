<!-- Managed from AloysJehwin/Jeffi_Stores (infra/oss/templates); edits here are overwritten by the next export. -->
<p align="center"><a href="https://github.com/Jeffi-ERP"><img src="https://raw.githubusercontent.com/Jeffi-ERP/.github/main/assets/jeffi-erp-logo.svg" width="64" alt="Jeffi ERP"></a></p>

# storefront-service

Customer storefront (Next.js): catalogue, search, cart, checkout and accounts.

Part of [Jeffi ERP](https://github.com/Jeffi-ERP), where the Jeffi Stores commerce platform is developed in the open. In the workspace this repo is `storefront-service/`. It builds and tests inside the assembled workspace, not on its own.

## Set up

```bash
git clone https://github.com/Jeffi-ERP/workspace.git jeffi-erp
cd jeffi-erp
npm run setup -- --creds offline       # clones every Jeffi ERP repo, then the database, .env.local and a local admin
```

[Set up the workspace](https://github.com/Jeffi-ERP/.github/blob/main/CONTRIBUTING.md#set-up-the-workspace) has the details and the same steps by hand. You never need Jeffi Stores' own keys. To change this repo, fork it and add your fork as a remote inside `storefront-service/`.

## How a change gets in

1. Open a pull request against `main`. Nothing runs yet.
2. A maintainer reads it and adds the `ok-to-test` label. That runs **PR checks** and **Guard**. A new push removes the label until a maintainer looks again.
3. When both pass, a maintainer squash-merges it. The merge runs pre-build and build, then waits for a maintainer to approve the promotion.
4. After approval the change is opened as a pull request on [AloysJehwin/Jeffi_Stores](https://github.com/AloysJehwin/Jeffi_Stores) and ships with a later release. While an earlier change from this repo is still open there, it joins that pull request as its own commit, author kept, and the review starts again. The export from that release brings it back here.

`.github/`, `LICENSE`, `infra/docs/CODE_STYLE.md` and the code map in `graphify-out/` (and `oss/` and `CLAUDE.md` in workspace) come from AloysJehwin/Jeffi_Stores, and Guard rejects pull requests that change them. Open an issue for those instead.

## Checks

| Stage | Check | Command (from the workspace root) |
|---|---|---|
| PR checks (after `ok-to-test`) | Conventions | `node infra/scripts/check-conventions.mjs --repo storefront-service` |
| PR checks (after `ok-to-test`) | Lint | `npx next lint storefront-service` |
| PR checks (after `ok-to-test`) | Type check | `npx tsc --noEmit -p storefront-service/tsconfig.typecheck.json` |
| PR checks (after `ok-to-test`) | Unit tests | `npx vitest run --config infra/vitest.config.ts --project storefront --passWithNoTests` |
| Pre-build (after merge) | Lint | `npx next lint storefront-service` |
| Pre-build (after merge) | Type check | `npx tsc --noEmit -p storefront-service/tsconfig.typecheck.json` |
| Build (after merge) | Unit tests | `npx vitest run --config infra/vitest.config.ts --project storefront --passWithNoTests` |
| Build (after merge) | Build | `npm run build:storefront` |

Run a stage locally from the workspace root: `node oss/checks.mjs storefront-service pr`.

## Licence

[GNU Affero General Public License v3.0](../LICENSE) (`AGPL-3.0-only`). You may use, modify and redistribute this code, including in production. If you distribute a modified version, or run one as a service that people use over a network, you must make its source available to those users under the same licence. Jeffi Stores also offers a commercial licence for use without those conditions. Contributions are accepted on the terms in [CONTRIBUTING](https://github.com/Jeffi-ERP/.github/blob/main/CONTRIBUTING.md).
