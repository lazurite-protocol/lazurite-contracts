# Lazurite Protocol

Lazurite is a multichain DeFi protocol for EVM-compatible ecosystems. It provides an ERC-20 Token Factory, an ERC-721 & ERC-20 Liquidity Locker, Token Vesting and Multisender. The Liquidity Locker ships as two separate immutable contracts: one for ERC-20 tokens / ERC-20 LP, and one for ERC-721 V3 LP positions.

- Website: [https://lazurite.app](https://lazurite.app)
- X: [@lzrtte](https://x.com/lzrtte)
- Contracts: [lazurite-protocol/lazurite-contracts](https://github.com/lazurite-protocol/lazurite-contracts)

## Security model

**Non-upgradeable • Zero Admin Withdraw • Immutable**

- No proxies and no upgrade authority.
- No owner, admin, rescue, or privileged withdrawal path.
- Assets remain non-custodial and can only be withdrawn by the recorded owner or beneficiary.
- V3 swap fees are collected by the position owner without unlocking the NFT.
- OpenZeppelin SafeERC20 is used for token transfers and fee-on-transfer accounting.
- Every deployment is immutable and independently verifiable on-chain.

## Architecture

| Contract | Responsibility |
| --- | --- |
| TokenFactory | Deploys fixed-supply OpenZeppelin ERC-20 tokens with a public on-chain registry |
| LiquidityAndTokenLocker | Locks ERC-20 tokens and ERC-20 LP tokens (V2-style pools) until a timestamp; owner-only withdrawal. Does not accept ERC-721 positions. |
| TokenVesting | Linear vesting with an optional cliff; beneficiary-only release |
| V3LiquidityLocker | Locks ERC-721 V3 / Algebra LP positions via a Uniswap V3-compatible NonfungiblePositionManager `collect` interface; owner-only swap fee collection and post-unlock withdrawal |
| LazuriteMultisender | Batch native coins or ERC-20 tokens to up to 250 recipients in one transaction; immutable protocol fee and no admin withdrawal |

**Two lockers, by design.** ERC-20 tokens and ERC-20 (V2-style) LP tokens are fungible balances, so they are handled by `LiquidityAndTokenLocker`. V3 / Algebra LP positions are ERC-721 NFTs with per-position fee collection, so they are held separately by `V3LiquidityLocker`. The two are independent contracts with different addresses and bytecode; the launchpad routes the ERC-20 tab to the V2 locker and the ERC-721 tab (BarkSwap V3 LP positions) to the V3 locker. Both are non-upgradeable and ownerless.

The V3 locker accepts standard ERC-721 NonfungiblePositionManager positions whose manager exposes the Uniswap V3 / Algebra `collect((tokenId, recipient, amount0Max, amount1Max))` interface (BarkSwap / Algebra on DogeOS, Uniswap V3-compatible NPMs). It does not custody private keys, upgrade positions, or expose an administrative withdrawal path.

## Deployments

### DogeOS Chikyū Testnet — first active test network

Chain ID: **6281971**

| Contract | Address | Purpose |
| --- | --- | --- |
| TokenFactory | 0x553A3e2bcad83eEbDB8B860ef7169d9C8D52a8f9 | ERC-20 token deployment and registry |
| LiquidityAndTokenLocker | 0xC74F9aFAcD95d74A170a3275F14c38f9273824E2 | ERC-20 tokens & V2 LP locking (V2 locker) |
| TokenVesting | 0x8d0Fe34995e20FD5C2abB773639Ed6f37c148558 | Linear token vesting |
| V3LiquidityLocker | 0x112C276062FB38B40398AE403651C57c7f9934B6 | V3 / Algebra ERC-721 LP locking (V3 locker) |
| LazuriteMultisender | 0x91C14FB2d21EE9d6003e7B523406dE0484d2eACc | Batch native and ERC-20 payments |

Explorer: [DogeOS Chikyū Testnet](https://blockscout.testnet.dogeos.com)

DogeOS Chikyū is a testnet: deployed tokens and fees have no monetary value.

The app routes ERC-20 locks to `LiquidityAndTokenLocker` and BarkSwap V3 LP (ERC-721) locks to `V3LiquidityLocker`; both appear in Manage and Proof of Lock.

Additional EVM deployments can be added without changing the protocol architecture.

## Repository layout

~~~
src/
  StandardERC20.sol
  TokenFactory.sol
  LiquidityAndTokenLocker.sol
  TokenVesting.sol
  V3LiquidityLocker.sol
  interfaces/
test/
  *.t.sol
script/
  Deploy.s.sol
  DeployV3.s.sol
  DeployMultisender.s.sol
~~~

## Build and test

Requirements: [Foundry](https://book.getfoundry.sh/).

~~~bash
cd contracts
forge build
forge test -vvv
~~~

The suite covers factory deployment, vesting with fee-on-transfer tokens, locker accounting, ownership, V3 NFT custody, fee collection, early-withdrawal protection, and lock extension rules.

## Deploy

Use a dedicated deployer key. Never commit a private key or seed phrase.

~~~bash
export RPC_URL=<RPC_URL>
export CHAIN_ID=<CHAIN_ID>
export PRIVATE_KEY=0x...

forge script script/Deploy.s.sol:Deploy \
  --rpc-url "$RPC_URL" \
  --broadcast \
  -vvv

forge script script/DeployV3.s.sol:DeployV3 \
  --rpc-url "$RPC_URL" \
  --broadcast \
  -vvv

forge script script/DeployMultisender.s.sol:DeployMultisender \
  --rpc-url "$RPC_URL" \
  --broadcast \
  -vvv
~~~

The deploy scripts use the configured deployment chain and write metadata under the deployments directory. Delete Foundry cache after deploying a real key.

## Verification

Verify against the Blockscout-compatible API of the target network:

~~~bash
forge verify-contract <ADDRESS> <SOURCE_PATH>:<CONTRACT_NAME> \
  --chain-id <CHAIN_ID> \
  --verifier blockscout \
  --verifier-url <EXPLORER_VERIFIER_URL> \
  --constructor-args <ABI_ENCODED_ARGS>
~~~