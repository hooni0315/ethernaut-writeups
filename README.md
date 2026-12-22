# Ethernaut Write-ups

My write-ups for [OpenZeppelin Ethernaut](https://ethernaut.openzeppelin.com).
I only post levels I solved myself, and I focus on where I got stuck and what I learned, not just the answer.

Korean versions are in [`ko/`](ko/).

## Progress

| # | Level | Key concept | Write-up |
|---|-------|-------------|----------|
| 0 | Hello Ethernaut | All on-chain data is public | [EN](levels/00-hello-ethernaut.md) · [KO](ko/00-hello-ethernaut.md) |
| 1 | Fallback | Weak access control in `receive()` | [EN](levels/01-fallback.md) · [KO](ko/01-fallback.md) |
| 2 | Fallout | Constructor name typo | [EN](levels/02-fallout.md) · [KO](ko/02-fallout.md) |
| 3 | Coin Flip | Predictable on-chain randomness | [EN](levels/03-coin-flip.md) · [KO](ko/03-coin-flip.md) |

## Setup

- Network: Ethereum Sepolia testnet
- Tools: MetaMask, browser DevTools console, [Sepolia Etherscan](https://sepolia.etherscan.io)

## Format

Each write-up follows the same structure:

1. Goal: what the level asks for
2. Solution: what I actually did, in order
3. Where I got stuck: mistakes and how I fixed them
4. Takeaways: the security concept behind the level
