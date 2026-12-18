Level 0: Hello Ethernaut
Goal

Learn how to call smart contract functions directly from the browser console.

Solution
Calling await contract.info() returned a message telling me which function to call next. Following the hints, I called info1(), info2("hello"), infoNum(), info42(), theMethodName(), and method7123949() in order.
Some functions take parameters and some don't. info2 needed "hello", and passing a value to a function with no parameters threw an error.
The last hint said "If you know the password, submit it to authenticate()", but the password was never shown anywhere.
I listed the contract's functions with contract.abi.map(x => x.name). The ABI is a list of the functions a contract exposes. That's where I found a function called password.
Calling await contract.password() returned the password in plain text. I passed it to authenticate() and confirmed the level was cleared when getCleared() returned true.
Where I got stuck

"Get New Instance" kept reverting.

Failed transaction: 0xfbd2...e2f7
On the explorer, it used 2,436,490 of its 2,700,000 gas limit and reverted with no reason message.
I suspected the gas limit set by the site was too low, so I raised it to 8,000,000 in MetaMask manually, and it went through.
Takeaways
Anyone can read data stored on a blockchain. If a contract stores a password, a single function call reveals it.
Not only stored values but also the inputs sent to functions are public. The password I passed to authenticate() is still visible in the input data of my transaction.
"If I hide it, nobody will see it" does not hold on a blockchain. Anything that must stay secret should not go on-chain.
Read-only calls return immediately, while state-changing calls (authenticate) are transactions that need wallet approval and gas.
