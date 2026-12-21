<p align="center">
  <img src="https://raw.githubusercontent.com/team-unitary/.github/main/profile/unitary.svg" width="76" alt="Unitary logo">
</p>

<h1 align="center">Unitary</h1>

<p align="center">
  <b>Compute, tokenized.</b><br>
  One onchain credit for GPUs, 24/7 AI agents and every AI workload, on Robinhood Chain.
</p>

<p align="center">
  <a href="https://unitary.cloud">Website</a> ·
  <a href="https://unitary.cloud/app">App</a> ·
  <a href="https://api.unitary.cloud/v1/listings">Live GPU prices</a> ·
  <a href="https://github.com/team-unitary/.github/blob/main/SECURITY.md">Security</a>
</p>

---

## What Unitary is

Unitary sells one universal compute credit, **CC**.

- **1 CC = $0.01, fixed.** CC is an ERC-20 token on Robinhood Chain.
- **Buy it** with USDG, ETH or stock tokens, in one transaction.
- **Spend it** by the minute on GPU rentals and on hosting AI agents around the clock.
- **Send it** to any wallet. Whoever holds CC can rent with it, which lets a team share one balance or an AI agent pay for its own compute.

There are no accounts and no emails. A wallet is the login, and the CC in it is the balance.

## How it works

1. **Deposit.** The app shows the exact credits you will get before you sign. Tokens are swapped to USDG and credits are minted in your own transaction.
2. **Rent.** Pick a GPU and prepay minutes. The credits are locked in an escrow contract and the machine starts.
3. **Pay for what you use.** Billing is per started minute and is settled onchain every 15 minutes.
4. **Stop any time.** Unused minutes are refunded to your wallet, and every job ends with a public onchain receipt.

If a machine never starts, the job is cancelled and fully refunded. If the platform ever goes silent, you can close your job from your own wallet and take the remaining credits back.

## What we build

| Component | What it is |
|---|---|
| **Contracts** | The CC token, the vault that sells it, the payment router, the job escrow, and the supplier registry and payouts. Solidity, Hardhat. |
| **SDK** | `@unitary/sdk`: sign in, buy credits, rent, wait until running and stop, from any TypeScript app or AI agent. |
| **Node agent** | Runs on a GPU owner's machine: heartbeat, benchmark, and rented jobs in Docker. |
| **App and API** | The web app at [unitary.cloud](https://unitary.cloud), and the backend that starts machines, meters usage and settles onchain. |

## Unitary token (UNTR)

| | |
|---|---|
| Name | Unitary |
| Symbol | UNTR |
| Chain | Robinhood Chain, chain id `4663` |
| Contract address | [`0x638d22df6f049a1c56abe9ab0e72a561a14a8680`](https://robinhoodchain.blockscout.com/address/0x638d22df6f049a1c56abe9ab0e72a561a14a8680) |

This is the only official UNTR contract address. Always check it before you trade or transfer.

## Mainnet contracts

Robinhood Chain, chain id `4663`.

| Contract | Address |
|---|---|
| ComputeCredit (CC) | [`0xad0dec421fb1d92f8cd4261f8ca9cd963a1e00b3`](https://robinhoodchain.blockscout.com/address/0xad0dec421fb1d92f8cd4261f8ca9cd963a1e00b3) |
| CreditVault | [`0x635be545177a580fa98442c3e1cf46b92db87dc8`](https://robinhoodchain.blockscout.com/address/0x635be545177a580fa98442c3e1cf46b92db87dc8) |
| PaymentRouter | [`0x3e72c12c1bf65f160a89f39f1aefca053c27d0ec`](https://robinhoodchain.blockscout.com/address/0x3e72c12c1bf65f160a89f39f1aefca053c27d0ec) |
| PricingConfig | [`0x9fa34a14cadfa0582e33e194175d959b13dc1e26`](https://robinhoodchain.blockscout.com/address/0x9fa34a14cadfa0582e33e194175d959b13dc1e26) |
| JobEscrow | [`0xf9c05bd562d398497d2fecb6326dbe53a4c0525d`](https://robinhoodchain.blockscout.com/address/0xf9c05bd562d398497d2fecb6326dbe53a4c0525d) |
| BonusLedger | [`0x5100634fa6c9e415a9dd377f72283dbf36c8926f`](https://robinhoodchain.blockscout.com/address/0x5100634fa6c9e415a9dd377f72283dbf36c8926f) |
| SupplierRegistry | [`0x4d04e97da2c00e3451651d458e461907068ed35b`](https://robinhoodchain.blockscout.com/address/0x4d04e97da2c00e3451651d458e461907068ed35b) |
| PayoutVault | [`0x417defeeeeac73b928b24279bbfdee13dc01cc8c`](https://robinhoodchain.blockscout.com/address/0x417defeeeeac73b928b24279bbfdee13dc01cc8c) |

The same list is served live at [`api.unitary.cloud/v1/config`](https://api.unitary.cloud/v1/config).

## Status

- **Mainnet:** live since 21 December 2026, with deposit limits during launch.
- **Testnet:** contracts deployed on chain `46630`.
- **Community GPUs:** GPU owners will be able to list their own machines and earn. Not yet enabled on mainnet.

## Contact

- General and partnerships: **contact@unitary.cloud**
- Security reports: see the [security policy](https://github.com/team-unitary/.github/blob/main/SECURITY.md)
