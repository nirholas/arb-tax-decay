# ArbTaxDecay

ArbTaxDecay is a Uniswap v4 hook that raises a pool's swap fee the longer the pool has gone without a trade, so the arbitrageur who brings a stale price back to market pays more to the liquidity providers. It is unaudited and needs no price oracle.

- **Site:** https://arb-tax-decay.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/ArbTaxDecayHook.sol`](src/hooks/ArbTaxDecayHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeSwap` (2 of 14, address mask `0x1080`) |
| Fee | Dynamic LP fee. `beforeSwap` returns the fee with the override flag, so the pool must be created with `LPFeeLibrary.DYNAMIC_FEE_FLAG` |
| Fee curve | `baseFee + maxSurcharge * elapsed / (elapsed + halfLife)`, clamped to the protocol maximum of 100%. `elapsed` is seconds since the pool's last swap (or its initialization) |
| Where value goes | The surcharge is an LP fee, paid to in-range liquidity by the pool. The hook has no payable function and takes no balance delta, so it holds no swapper funds |
| Pools served | Any number of pools, each with its own `baseFee`, `maxSurcharge` and `halfLife` |
| Admin | None. No owner, no pause, no upgrade path. Anyone may call `configure` for a pool that is not initialized yet |
| Constructor | `ArbTaxDecayHook(IPoolManager poolManager)` |
| Oracle | None |

## How it works

Loss-versus-rebalancing (LVR) is the main cost of providing liquidity to a constant-function AMM. It is paid when an arbitrageur moves a stale pool price back to the market price, and the size of that trade grows with how long the pool sat unpriced. A swap that lands one second after another swap is almost certainly not an arbitrage, because the reference price had no time to drift.

The hook turns that observation into a fee. On every swap it reads the time since the previous swap, stores the new timestamp, and returns a fee that adds a surcharge to `baseFee` along a saturating curve capped at `maxSurcharge`:

```
surcharge(elapsed) = maxSurcharge * elapsed / (elapsed + halfLife)
```

At `elapsed == halfLife` the swapper pays half the cap. A swap in the same second as the previous one pays only `baseFee`. The curve approaches `maxSurcharge` but never reaches it. Because only time enters the formula, there is nothing to manipulate and no liveness dependency on a feed.

Waiting longer to arbitrage a pool only raises the toll, so the cheapest way to pay less is to trade the pool more often, which keeps the price fresh for everyone else. Only swaps restart the clock: adding or removing liquidity does not.

Two read functions let an integrator quote the curve without a swap: `quoteFee(poolId)` for a swap landing now, and `feeAfter(poolId, quietSeconds)` for any hypothetical gap. Each swap emits `StalenessPriced(id, elapsedSeconds, fee)`.

## Prior art

Dynamic-fee hooks keyed on realized volatility or on price movement are common, and the loss-versus-rebalancing literature (Milionis, Moallemi, Roughgarden, Zhang) motivates charging arbitrageurs more. Keying the fee on time since the last trade rather than on a price signal is what is new here, and it is what removes the oracle.

## Where it does not help

On a pool that trades continuously the surcharge is near zero, so this does nothing for a busy major pair. It is aimed at the long tail, where pools sit quiet for minutes or hours and the arbitrage on the first trade back is the whole of the provider loss.

## Using it

Deploy the hook with the chain's v4 `PoolManager` as its only constructor argument (see [Deploy](#deploy); the address must have the `0x1080` bits, so the deploy script mines a CREATE2 salt). Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band: call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists its parameters can no longer change.

```solidity
hook.configure(
    key,
    ArbTaxDecayHook.Config({
        baseFee: 500,        // 0.05% when the pool traded in the same second
        maxSurcharge: 9500,  // up to 0.95% more
        halfLife: 600        // ten quiet minutes add half of maxSurcharge
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

The pool's `fee` field must be `LPFeeLibrary.DYNAMIC_FEE_FLAG`. The hook rejects a pool initialized without it.

`configure` is not locked by the first call, only by initialization: until the pool exists, anyone can call it again and overwrite the terms (`test_configure_canBeRepeatedUntilThePoolIsInitialized` pins this). Configure and initialize in the same transaction, from a script or a multicall, so nobody can slip in between.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `baseFee` | `uint24` | hundredths of a bip (`3000` = 0.30%) |
| `maxSurcharge` | `uint24` | hundredths of a bip (`3000` = 0.30%) |
| `halfLife` | `uint32` | seconds |

## FAQ

### What is ArbTaxDecay?

A Uniswap v4 hook that makes the swap fee depend on how long a pool has been quiet. The fee starts at `baseFee` for back-to-back swaps and climbs toward `baseFee + maxSurcharge` the longer nobody trades.

### How does it reduce loss-versus-rebalancing for liquidity providers?

The arbitrage that corrects a stale price is large exactly when the pool has been idle. Charging more after a long gap means that arbitrage pays a bigger fee to in-range LPs. It does not stop the arbitrage and it does not guarantee the LP comes out ahead.

### Does it use a price oracle?

No. The fee is a function of block timestamps only: the time of the previous swap and the current block time.

### Where does the extra fee go?

To liquidity providers. The hook returns an LP fee override, which the `PoolManager` applies to the swap like any other LP fee. The hook never receives tokens.

### Who can change the fee parameters?

Nobody after the pool is initialized. Before that, anyone can call `configure` for that pool key, and the last call wins. Configure and initialize in one transaction.

### Which chains does it work on?

Any chain with a Uniswap v4 `PoolManager`. [`src/libraries/Chains.sol`](src/libraries/Chains.sol) carries the `PoolManager` address for 18 chains (including Ethereum, Base, Arbitrum, Optimism, Unichain, Polygon, BNB Chain and Robinhood Chain), and the deploy script reads it from `block.chainid`. The addresses in [`hook.json`](hook.json) marked `deterministic` are mined CREATE2 results with no code at them: nothing in this repository is deployed.

### Is it audited? Is it safe to use with real funds?

No third party has reviewed it. It is built on OpenZeppelin's `BaseOverrideFee` hook base and tested against a real `PoolManager` with unit and fuzz tests, which is not an audit.

### Is it useful on a busy pair?

No. On a pool that trades every few seconds the surcharge stays near zero. It targets pools that sit idle for minutes or hours.

## What it reverts with

| Error | Meaning |
| --- | --- |
| `FeeTooLarge(uint24)` | A fee was configured above the protocol maximum of 100%. |
| `InvalidHalfLife()` | `halfLife` was zero, which would make every swap pay the full surcharge. |
| `NotDynamicFee()` | The hook was attempted to be initialized with a non-dynamic fee. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `SurchargeTooLarge()` | `baseFee + maxSurcharge` must leave room under the 100% protocol maximum. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `afterInitialize`
- `beforeSwap`

Mask: `0x1080`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # ArbTaxDecay
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # mev, lvr, dynamic-fee, oracle-free
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/arb-tax-decay
cd arb-tax-decay
forge build
forge test
```

Foundry 1.7 or newer, Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage).

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs a funded deployer on the target chain: `PRIVATE_KEY` in the environment, or `--account` / `--ledger`. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Built on OpenZeppelin's hook bases and tested against a real `PoolManager`. No third party has reviewed this code. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

<!-- three.ws:growth -->
## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/arb-tax-decay` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/arb-tax-decay/issues) or [start a discussion](https://github.com/nirholas/arb-tax-decay/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
