# Level 1: Fallback

## 목표
- owner 되기
- 컨트랙트 잔액 0으로 만들기

## 풀이 과정
1. `contract.abi.map(x => x.name)`으로 확인하니 undefined가 2개 있었다.
   `x.type`으로 다시 확인하니 하나는 constructor, 하나는 receive였다.

2. 코드를 분석하니 owner가 되는 방법이 2가지 있었다.
   - `contribute()`: owner보다 기여금이 많아야 하는데, owner의 기여금은 1000 ETH이고 한 번에 0.001 ETH 미만만 보낼 수 있어 불가능했다.
   - `receive()`: 보낸 금액이 0보다 크고 내 기여금도 0보다 크면 owner가 된다. 하지만 내 기여금이 0이라 바로는 불가능했다.

   따라서 contribute로 기여금을 먼저 만든 뒤 receive를 실행하는 방식으로 접근했다.

3. 실행
   ```js
   await contract.contribute({value: toWei("0.0001")})       // 기여금 만들기
   await contract.sendTransaction({value: toWei("0.0001")})  // receive 실행
   await contract.withdraw()                                  // 출금
   ```
   sendTransaction은 함수 이름 없이 ETH만 보내므로 receive가 실행된다.

4. owner가 player로 바뀐 것과 잔액이 0인 것을 확인하고 제출했다.

## 삽질한 것
- `await contract.getContribution())).toString()`을 입력했다가 SyntaxError가 발생했다. 괄호 개수가 맞지 않았다.
  `(await contract.getContribution()).toString()`처럼 앞부분을 괄호로 감싸야 한다.

## 배운 것
- ETH를 보내는 방법은 2가지다. 함수를 호출하면서 value로 보내는 것과, 함수 없이 ETH만 보내는 것(receive 실행)이다.
- receive 안에 owner를 바꾸는 코드를 넣으면 위험하다.
- 한 방법이 막혀도 다른 함수로 조건을 충족시킬 수 있다.
- 새 문제를 풀 때는 `abi.map(x => [x.type, x.name, x.stateMutability])`로 구조부터 확인하는 것이 좋다.
