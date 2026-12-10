# AGENTS.md

Notes for AI coding agents working in this repository. Everything here comes from the files in the tree.

## What this repository is

ArbTaxDecay is a Uniswap v4 hook (Solidity 0.8.26, Foundry, EVM `cancun`) that raises a pool's LP fee the longer the pool has gone untraded. It claims `afterInitialize` and `beforeSwap` (address mask `0x1080`), has no owner and holds no funds. It is unaudited.

## Layout

- `src/hooks/ArbTaxDecayHook.sol`: the hook. The NatSpec holds the summary, prior art and limitation that feed `hook.json` and the site.
- `src/base/`: `ForgeFeeHook` (OpenZeppelin `BaseOverrideFee` plus metadata), `PoolConfigurable` (permissionless per-pool configuration, locked by pool initialization), `ForgeMetadata` (`hookName`, `hookVersion`, `specURI`, `hookTags`).
- `src/libraries/`: `FeeMath` (saturating curve, clamped add), `Chains` (v4 `PoolManager` address per chain id).
- `src/demo/`: token and router used by the local demo only.
- `test/ArbTaxDecayHook.t.sol`: unit and fuzz tests against a real `PoolManager`. `test/utils/ForgeTest.sol` is the shared harness.
- `script/Deploy.s.sol`: mines a CREATE2 salt and deploys. `script/DeployLocal.s.sol`: anvil demo stack, writes `web/local.json`.
- `hook.json`: generated manifest (permissions, errors, deployments). `specURI()` points at its published copy.
- `web/`: static site. `web/src/index.html` is the source, `web/build.mjs` writes `web/dist` (gitignored).
- `docs/`: `deploying.md`, `integrating.md`. `lib/`: git submodules.

## Commands

```bash
git clone --recurse-submodules https://github.com/nirholas/arb-tax-decay
forge build
forge test            # 14 tests, fuzz runs 512 by default
node web/build.mjs    # builds web/dist, no npm install needed
```

There is no npm install step: `package.json` only names scripts that call `forge` and `node`.

## Rules

- A change to a permission flag changes the required address bits. Update `Deploy.s.sol` `FLAGS`, the test's `deployHookTo` flags, `hook.json` and the README together.
- `configure` is locked by pool initialization only, so a second call before `initialize` overwrites the first. Do not describe it as one-shot.
- Do not describe the hook as deployed, audited or production-ready. The addresses in `hook.json` marked `deterministic` have no code at them.
- Never commit `.env` or a private key. `PRIVATE_KEY` and `RPC_URL` come from the environment.
- Do not add GitHub Actions workflows.
- Commit messages follow `type(scope): what changed and why`.

## Where to raise things

- Bugs and ideas: https://github.com/nirholas/arb-tax-decay/issues
- Security issues: https://github.com/nirholas/arb-tax-decay/security/advisories/new, never a public issue.
