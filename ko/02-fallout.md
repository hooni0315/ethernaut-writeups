# Level 2: Fallout

## 목표
- owner 되기

## 풀이 과정
1. `contract.abi.map(x => [x.name, x.type, x.stateMutability])`로 확인하니 constructor가 없고 6개가 모두 function이었다.

2. 코드를 보니 `/* constructor */` 주석이 붙은 함수의 이름이 컨트랙트 이름 `Fallout`이 아니라 `Fal1out`(숫자 1)이었다.
   초창기 Solidity는 컨트랙트와 같은 이름의 함수를 constructor로 취급했다. 이름이 한 글자 달라서 이 함수는 constructor가 아니라 아무나 언제든 호출할 수 있는 일반 함수가 됐다.

3. 실행
   ```js
   await contract.Fal1out()   // owner = msg.sender 실행
   await contract.owner()     // player와 같은지 확인
   ```
   owner가 player로 바뀐 것을 확인하고 제출했다.

## 삽질한 것
- 처음 ABI를 확인할 때 `stateMutability`를 `stateMutablility`로 잘못 입력해서 세 번째 값이 모두 `undefined`로 나왔다. 오타를 고치니 `payable`, `view` 등이 정상적으로 나왔다.

## 배운 것
- 글자 하나 차이로 constructor가 일반 함수가 될 수 있다. 이 문제는 실제 사고(Rubixi)를 바탕으로 만든 문제이고, 이런 사고 때문에 이후 `constructor` 키워드가 따로 생겼다.
- ABI에 constructor가 없거나, 주석과 실제 `type`이 다르면 의심해야 한다.
- `public` 변수는 getter 함수가 자동으로 생겨서 바깥에서 함수로 읽을 수 있다. 그래서 `owner()`를 읽을 수 있었다. Level 0에서 `password()`를 읽었던 것도 같은 원리다.
