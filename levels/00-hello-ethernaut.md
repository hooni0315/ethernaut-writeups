# Level 0: Hello Ethernaut

## 목표

브라우저 콘솔에서 스마트 컨트랙트의 함수를 직접 호출하는 방법 익히기.

## 풀이 과정

1. `await contract.info()`를 호출하니 다음에 부를 함수를 알려주는 문장이 나왔다. 이후 힌트를 따라 `info1()`, `info2("hello")`, `infoNum()`, `info42()`, `theMethodName()`, `method7123949()` 순서로 호출했다.
2. 함수마다 파라미터를 받는 것과 받지 않는 것이 있었다. `info2`는 `"hello"`를 넣어야 했고, 파라미터가 없는 함수에 값을 넣으면 오류가 났다.
3. 마지막 힌트는 "비밀번호를 알면 `authenticate()`에 제출하라"였는데, 비밀번호는 어디에도 나오지 않았다.
4. `contract.abi.map(x => x.name)`으로 컨트랙트의 함수 목록을 확인했다. ABI는 컨트랙트가 어떤 함수를 갖고 있는지 적어둔 목록이다. 여기서 `password`라는 이름을 발견했다.
5. `await contract.password()`를 호출하니 비밀번호가 그대로 나왔고, 이를 `authenticate()`에 넣어 통과했다. `getCleared()`가 `true`를 반환하는 것으로 확인했다.

## 삽질한 것

Get New Instance가 계속 revert됐다.

- 실패한 트랜잭션: [0xfbd2...e2f7](https://sepolia.etherscan.io/tx/0xfbd2eea34983a9affbb7d669888d7dbdf312d066694d3da9ca0ed14b6bf7e2f7)
- 탐색기에서 보면 가스 한도 2,700,000 중 2,436,490을 쓰고 이유 메시지 없이 실패했다.
- 사이트가 자동으로 넣는 가스 한도가 부족한 것으로 보고, MetaMask에서 가스 한도를 8,000,000으로 직접 올렸더니 통과했다.

## 배운 것

- 블록체인에 올라간 데이터는 누구나 읽을 수 있다. 컨트랙트에 비밀번호를 저장해 두면 함수 한 번 호출로 읽힌다.
- 저장된 값뿐 아니라 함수에 넣어 보낸 입력값도 공개된다. 내가 `authenticate()`에 넣은 비밀번호도 [트랜잭션](https://sepolia.etherscan.io/tx/0xbf04e2fd58c60e4901179e43e0317f3d00a0d2c4d9d849c6d5dccf87e2b38a91)의 입력 데이터 안에 그대로 남아 있다.
- "숨겨 놓으면 못 보겠지"라는 가정은 블록체인에서 성립하지 않는다. 비밀이어야 하는 정보는 올리면 안 된다.
- 값을 읽기만 하는 호출은 바로 답이 오고, 상태를 바꾸는 호출(`authenticate`)은 트랜잭션이라 지갑 승인과 가스비가 필요하다.
