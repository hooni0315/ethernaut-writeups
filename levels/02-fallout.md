# Level 2: Fallout

## Goal
- Become the owner of the contract

## Solution
1. `contract.abi.map(x => [x.name, x.type, x.stateMutability])` showed no constructor. All six entries were functions.

2. In the code, the function marked with a `/* constructor */` comment was named `Fal1out` (with the digit 1), not `Fallout`, the name of the contract.
   Early versions of Solidity treated a function with the same name as the contract as its constructor. Because the name differs by one character, this function is not a constructor but a regular function that anyone can call at any time.

3. Execution
   ```js
   await contract.Fal1out()   // runs owner = msg.sender
   await contract.owner()     // check that it matches player
   ```
   I confirmed that the owner had changed to `player` and submitted the instance.

## Where I got stuck
- When I first checked the ABI, I mistyped `stateMutability` as `stateMutablility`, so the third value showed `undefined` for every entry. After fixing the typo, values like `payable` and `view` appeared correctly.

## Takeaways
- A one-character typo can turn a constructor into a regular function. This level is based on a real incident (Rubixi), and incidents like this led Solidity to introduce a dedicated `constructor` keyword.
- If the ABI has no constructor, or a comment does not match the actual `type`, treat it as suspicious.
- A `public` state variable automatically gets a getter function, so it can be read from outside. That is why `owner()` was callable. Reading `password()` in Level 0 worked the same way.
