## 프로젝트 환경 셋팅
1. `npm init` : package.json 만들어주는 역할
2. `npm install webpack --save-dev` : 웹팩 설치하는 역할. `--save-dev`를 붙이면 package.json에 심어지게 된다. 개발모드일 땐 `-dev`를 붙여야 하고, 아니면 생략가능하다.
3. package.json의 scripts 내부에 `"start": "webpack"`라고 넣기 : 원래는 node_modules에서 직접 찾아 webpack을 실행해줘야 하는데, package.json의 scripts에 정의해서 실행하기 편하도록 명령어를 만들 수 있는 것임
4. `vi webpack.config.js` : webpack.config.js 작성하기. 그러고나서 wq로 닫으면 IDE에서도 이 파일을 가시적으로 확인 가능
```js
var path = require('path');

module.exports = {
  entry: './src/index.js', // bundle로 묶일 대상의 js파일명들
  output : {
  filename: 'bundle.js', // bundle의 결과로 만들어질 js파일명
  path: path.resolve(__dirname, 'list') // bundle의 결과로 만들어질 js파일이 생성될 경로
  },
  module: {
    rules: [{ // 추후 여기에 규칙을 추가하는 것도 가능
    }]
  }
}
```
5. npm run start : 웹팩을 실행시키기 => 그 결과로 bundle.js가 만들어진다!
6. src 디렉토리를 만든 후 index.js를 그 안에 만들어주기. 테스트를 위해 ` console.log("성공이다");` 정도의 코드를 작성해둠.
7. index.html(보여질 화면을 위한 html파일)을 만들고, 아래와 같이 script를 파일 후반부에 추가하여 bundle.js 불러오기
```html
<script src="./list/bundle.js"></script>
```
8. html파일을 브라우저에서 열기 => html파일의 내용과 더불어 console창에 "성공이다"가 찍히게 됨 (= 셋팅 완료)