### 알게된 사실

- 컨트랙트에서 트랜잭션이 필요한 메소드가 있고, 필요없는 메소드가 있다.
  - 조회하는 거는 트랜잭션이 필요 없고, 데이터 저장/수정 또는 연산이 있는 함수는 트랜잭션이 발생한다.

- infura(테스트넷에 접속하게 해주는 provider)에서는 `sendTransaction`을 지원하지 않는다.
  - 트랜잭션을 발생시키려면 개인키가 필요하기 때문
  - 따라서 infura를 통해서 접속하는 것이 아닌 개별 노드를 구축해야 하며, 이 방법은 보안상 추천하지 않는다고 한다.
- 트랜잭션 발생은 송금(transfer)하는 것뿐만 아니라, 컨트랙트에서 데이터를 저장/수정 또는 연산하는 함수를 호출하면 트랜잭션이 발생한다.
  - web3에서 내부적으로 `sendTransaction` 을 호출한다.
  - 즉, infura를 이용하여 테스트넷에 접속하는 이상, 단순하게 메소드를 호출하는 방식은 통하지 않음
  - 컨트랙트 트랜잭션 발생 메소드 호출 방법 ([참고](https://ethereum.stackexchange.com/questions/51693/how-execute-a-contract-method-with-private-key-sign-send-method))
    - 사용자로부터 개인키를 받아서 `sendSignedTransaction` 을 이용해야한다.

### 코드로 호출하기 (web3)

- web3 provider : infura (일일 요청 100,000회 제한 - 무료)
- infura API key, ABI, CA, private_key(개인키)는 `config.json` 파일에 옮겨서, 파일을 읽는 방식
- ABI는 Remix IDE에서 컨트랙트를 컴파일하면 밑에 복사버튼 있음
- CA는 배포된 후 컨트랙트의 주소를 가리킴

```jsx
var fs = require('fs');
var jsonFile = fs.readFileSync('./config.json', 'utf8');
var jsonData = JSON.parse(jsonFile);

var Web3 = require("web3");
var web3 = new Web3(new Web3.providers.HttpProvider(`https://ropsten.infura.io/v3/${jsonData.infura_api_key}`));

var ABI = jsonData.abi;
var CA = jsonData.ca;
var contract = new web3.eth.Contract(ABI, CA);

// getItem(0) 메소드 호출 (트랜잭션 발생 x)
contract.methods.getItem(0).call()
  .then(function(data) {
    console.log(data);
  })
  .catch(function(err) {
    console.log(err);
  });

var PRIVATE_KEY = jsonData.private_key;
var sender = "0xB94e68f021ebB9c68f48cE240448034979318150"

// addItem([name: string, qty: uint64]) 메소드 호출 (트랜잭션 발생 o)
var encodedABI = contract.methods.addItem(["test5", 55]).encodeABI();
web3.eth.accounts.signTransaction(
  {
    data: encodedABI,
    from: sender,
    to: CA,
    gas: 4000000
  },
  PRIVATE_KEY,
  function(err, data) {
    if (err)  console.log(err);
    console.log("SIGN TRANSACTION RESULT");
    console.log(data);
  }
).then(function(signedTx) {
  web3.eth.sendSignedTransaction(signedTx.rawTransaction)
    .then(function(data) {
      console.log("SEND SIGNED TRANSACTION RESULT");
      console.log(data);
    })
    .catch(function(err) {
      console.log(err);
    })
});
```