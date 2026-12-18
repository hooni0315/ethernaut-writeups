# Level 1: Fallback

## Goal

- Become the owner of the contract
- Reduce the contract's balance to 0

## Solution

1. `contract.abi.map(x => x.name)` showed two entries named `undefined`.
   Checking `x.type` showed that one was the `constructor` and the other was `receive`.

2. Reading the code, I found two ways to become the owner.
   - `contribute()`: you need a larger contribution than the owner, but the owner starts with 1000 ETH and each call must send less than 0.001 ETH, so this was not realistic.
   - `receive()`: you become the owner if the amount sent is greater than 0 and your contribution is greater than 0. My contribution was 0, so this did not work right away.

   So my plan was to create a contribution with `contribute()` first, then trigger `receive()`.

3. Execution
   ```js
   await contract.contribute({value: toWei("0.0001")})       // create a contribution
   await contract.sendTransaction({value: toWei("0.0001")})  // trigger receive()
   await contract.withdraw()                                  // withdraw the balance
   ```
   `sendTransaction` sends ETH without calling any function, so `receive()` runs.

4. I confirmed that the owner had changed to `player` and the balance was 0, then submitted the instance.

## Where I got stuck

- I typed `await contract.getContribution())).toString()` and got a SyntaxError because the parentheses did not match.
  The correct form wraps the first part in parentheses: `(await contract.getContribution()).toString()`.

## Takeaways

- There are two ways to send ETH to a contract: attaching `value` to a function call, and sending ETH without calling any function (which runs `receive()`).
- Putting owner-changing logic inside `receive()` is dangerous.
- Even if one path is blocked, another function can be used to satisfy its condition.
- When starting a new level, check the contract's structure first with `contract.abi.map(x => [x.type, x.name, x.stateMutability])`.
