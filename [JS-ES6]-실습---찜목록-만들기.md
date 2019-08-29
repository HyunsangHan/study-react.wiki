## 프로젝트 환경 셋팅
- npm init : package.json 만들어주기
- npm install webpack --save-dev 
* [참고] --save-dev를 붙이면 package.json에 심어지게 된다.
* 개발모드일 땐 -dev를 붙이고, 아니면 생략가능하다.
원래는 node_modules에서 찾아서 webpack을 실행해줘야 하는데, package.json의 scripts에 정의해서 명령어를 만들 수 있음. "start": "webpack"라고 넣어주고
npm run start => 오류 남

vi webpack.config.js

```js
var path = require('path');

module.exports = {
  entry: './src/index.js',
  output : {
  filename: 'bundle.js',
  path: path.resolve(__dirname, 'list')
  },
  module: {
    rules: [{
    }]
  }
}

```

그러고 wq로 닫으면 IDE에서도 이 파일 확인 가능
index.html 파일을 만들어준다.
npm run start로 웹팩을 실행시켜준다. => bundle.js가 만들어진다!
src 디렉토리를 만든 후 Index.js를 그 안에 만들어준다

```html
<script src="./list/bundle.js"></script>
```
을 html파일의 후반부에 추가해줌.