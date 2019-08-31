## 프로젝트 환경 셋팅
### webpack 기본 환경설정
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
  path: path.resolve(__dirname, 'dist') // bundle의 결과로 만들어질 js파일이 생성될 경로
  },
  module: {
    rules: [{ // 추후 여기에 규칙을 추가하는 것도 가능
    }]
  }
}
```
5. npm run start : 웹팩을 실행시키기 => 그 결과로 bundle.js가 만들어진다!
6. src 디렉토리를 만든 후 index.js를 그 안에 만들어주기. 테스트를 위해 간단하게나마 js 코드를 작성해둠.
7. index.html(보여질 화면을 위한 html파일)을 만들고, 아래와 같이 script를 파일 후반부에 추가하여 bundle.js 불러오기
```html
<script src="./list/bundle.js"></script>
```
8. html파일을 브라우저에서 열기 => html파일의 내용과 더불어 console창에 "성공이다"가 찍히게 됨 (= 셋팅 완료)

### babel 환경설정
1. `npm install babel-preset-env --save-dev` : 바벨 설치
2. `npm install babel-loader @babel/core --save-dev` : 강좌에서는 이에 대한 설치를 언급하지 않았지만, 1만 설치할 경우 build가 제대로 되지 않는 현상이 있어서 구글링했고 이를 추가로 설치하여 오류를 해결했음
3. 아래와 같이 babel 관련하여 webpack.config.js에 설정 추가 (참고로, rules 내부에 추가되었음. 그 외에는 변동 없음)
```js
var path = require('path');

module.exports = {
  entry: './src/index.js',
  output : {
  filename : 'bundle.js',
  path : path.resolve(__dirname, 'dist')
  },
  module : { 
    rules : [{
      test : /\.js$/, // 파일이름 정규표현식
      include : path.resolve(__dirname, 'src'),
      use : {
        loader : 'babel-loader',
        options : {
          presets : [
            ['env', {
              'targets' : {
                'browsers' : ["last 2 versions", "ie 9"] // 브라우저별 최근 2개버전, 그리고 명시적으로 ie 9도 타겟으로 트랜스파일링을 해달라는 뜻
              },
              'debug' : true // 참고로, 이건 없어도 상관없음. 다만, 이게 있으면 debug 결과가 콘솔에 찍힘
            }]
          ]
        }
      }
    }]
  }
}
```
4. index.js에 ES6문법의 코드를 작성(테스트해보기 위함)
5. `npm run start` : webpack 실행. => build가 되어 bundle.js가 생성됨. 들어가보면 ES6를 활용해서 작성했던 코드가 ES5로 변환되어 있는 것을 볼 수 있음.