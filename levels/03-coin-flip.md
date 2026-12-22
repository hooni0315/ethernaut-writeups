# Level 3: Coin Flip

## Goal
- Guess the outcome of a coin flip correctly 10 times in a row

## Solution
1. `contract.abi.map(x => [x.name, x.type, x.stateMutability])` showed two functions besides the constructor: `consecutiveWins` (view) and `flip` (nonpayable). There was no payable function, so `flip` was the only attack surface.

2. In the code, the coin flip result is the hash of the previous block divided by `FACTOR` (2²⁵⁵). The result is either 0 or 1. If it matches my guess, `consecutiveWins` goes up by 1. If not, it is reset to 0.
   A block hash is public data on the blockchain that anyone can read. It looks random, but the result can be calculated in advance.

3. If I read the hash in the console, calculate the answer, and then send `flip`, a new block may be produced in the meantime and my transaction may land in a different block. So I wrote an attack contract that calculates the answer and calls `flip` in the same transaction.
   Everything in one transaction runs in the same block, so the hash of `block.number - 1` that my contract sees is the same one CoinFlip sees. That is why it always guesses correctly.
   ```solidity
   // SPDX-License-Identifier: MIT
   pragma solidity ^0.8.0;

   interface ICoinFlip {
       function flip(bool _guess) external returns (bool);
   }

   contract CoinFlipAttack {
       ICoinFlip public target;
       uint256 constant FACTOR = 57896044618658097711785492504343953926634992332820282019728792003956564819968; // 2^255, so the division result is 0 or 1

       constructor(address _target) {
           target = ICoinFlip(_target); // address of the CoinFlip instance to attack
       }

       function attack() external {
           uint256 blockValue = uint256(blockhash(block.number - 1)); // hash of the previous block as a number
           uint256 coinFlip = blockValue / FACTOR;
           bool side = coinFlip == 1 ? true : false; // same calculation as CoinFlip: 1 is true, 0 is false
           target.flip(side);
       }
   }
   ```

4. Execution
   - I compiled the contract in Remix, switched the Environment to Browser Extension (MetaMask), and deployed it to Sepolia. For the constructor's `_target`, I used the instance address from `contract.address` in the console.
   - I called `target` to check that it matched the instance address, then ran `attack` once.
   ```js
   (await contract.consecutiveWins()).toString()   // check that it is 1
   ```
   I ran `attack` again each time the previous transaction was confirmed, reached 10, and submitted the instance.

## Where I got stuck
- I tried to deploy with the Remix Environment still set to Monad VM. Remix VM and Monad VM are local chains that run only in the browser, so a contract deployed there cannot reach the instance on Sepolia. Switching to Browser Extension fixed it.
- At first I thought a wrong guess would keep my streak, so I assumed about 20 random guesses would be enough. In fact a wrong guess resets the streak to 0, so getting 10 in a row by guessing takes about 2,046 attempts on average.
- I tried to call `flip` 10 times at once with a loop. A loop runs inside one transaction, so every call runs in the same block. The second call fails the `lastHash == blockValue` check and reverts, and a revert undoes the whole transaction, including the first correct guess.

## Takeaways
- Randomness built from public values like block hashes is predictable. Proper randomness needs a verifiable external source such as Chainlink VRF.
- Everything inside one transaction runs in the same block, so the attack contract and the target contract see the same block data.
- The `lastHash` check stops multiple calls in one block, but it does not stop an attack that guesses correctly once per block.
- A wrong guess and a revert are different. On a wrong guess, `flip` runs to the end and the code stores 0. On a revert, the whole transaction is undone and the previous streak stays as it was.
