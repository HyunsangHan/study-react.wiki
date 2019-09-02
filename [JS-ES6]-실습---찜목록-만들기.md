## 프로젝트 환경 셋팅
### webpack 기본 환경설정
1. `npm init` : package.json 만들어주는 역할
2. `npm install webpack --save-dev` : 웹팩 설치하는 역할. `--save-dev`를 붙이면 package.json에 심어지게 된다. 개발모드일 땐 `-dev`를 붙여야 하고, 아니면 생략가능하다.
3. package.json의 scripts 내부에 `"build": "webpack"`라고 넣기 : 원래는 node_modules에서 직접 찾아 webpack을 실행해줘야 하는데, package.json의 scripts에 정의해서 실행하기 편하도록 명령어를 만들 수 있는 것임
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
5. npm run build : 웹팩을 실행시키기 => 그 결과로 bundle.js가 만들어진다!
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
      include : path.resolve(__dirname, 'src'), // src디렉토리에 있는 파일들을 대상으로 번들링하겠다는 뜻
      use : {
        loader : 'babel-loader',
        options : {
          presets : [
            ['@babel/preset-env', { // 원래 강의에서는 'env'를 넣으라고 했으나, 모듈 import가 인식되지 않길래 구글링하여 '@babel/preset-env'로 대체함으로써 문제해결함
              'targets' : {
                'browsers' : ["last 2 versions", "ie 9"] // 브라우저별 최근 2개버전, 그리고 명시적으로 ie 9도 타겟으로 트랜스파일링을 해달라는 뜻. 이에 따라, 필요한 플러그인들을 알아서 설치해줌.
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
5. `npm run build` : webpack 실행. => build가 되어 bundle.js가 생성됨. 들어가보면 ES6를 활용해서 작성했던 코드가 ES5로 변환되어 있는 것을 볼 수 있음.

### webpack-dev-server 활용 및 css/js 파일 불러오기

1. package.json의 scripts안에 `"devserver": "webpack-dev-server --inline"` 추가 : 참고로 여기서 --inline은 전체 화면을 새로고침해주는 옵션(사실은, 디폴트가 inline이라서 사실 굳이 써줄 필요는 없음)
2. webpack.config.js의 output안에 `publicPath : '/dist'`를 설정해줌.(참고로 여기서 dist는 bundle이 담기는 디렉토리명임)
devserver는 public path를 중요하게 보기 때문이라고 하며, 여기까지 설정하고나면 js파일을 수정하자마자 업데이트되어 브라우저에 반영되게 됨.
3. src디렉토리에 안에 css디렉토리를 만들고 index.css만들기
4. index.html에 `<link rel="stylesheet" href="./src/css/index.css">`를 추가하여 css파일 불러오기 (참고로, 웹팩로더에 css로더를 설치하면 css파일을 위와같은 방식이 아니라 js에서 import형태로 불러올 수도 있음)
5. src 아래에 대략 이런 식으로 main.js를 만들기 (import가 잘 되는지 테스트용)
```es6
class Blog {
  constructor() {
    console.log('Blog is stated!');
  }
}
export default Blog;
```
6. index.js에서 이걸 main.js의 이 class를 import해오기 (참고로 export default는 ES6에 추가된 것인데, 웹팩설정을 해두면 디폴트로 제공되는 기능이라 쓸 수 있음)
```es6
import blog from './main.js';
const myBlog = new blog();
```
7. `npm run devserver` : localhost:8080에서 코드가 실시간으로 실행되는 것을 확인 가능

## Keep 목록 구현하기
- XHR통신(XMLHttpRequest)



debugger를 중간에 낑겨놓고 화면을 띄우면
그 시점에서 이것저것 콘솔에서 디버깅해볼수있
this가 달라진것 같다면


<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>mini-pjt</title>
    <link rel="stylesheet" href="./src/css/index.css">
  </head>
  <body>
    <section class="controller">
      <button class="load-btn">Load</button>
    </section>
    <section class="blog-list">
      <h3>Total List</h3>
      <ul>
      </ul>
    </section>
    <section class="like-list">
      <h4>Keep List</h4>
      <ul>
      </ul>
    </section>
  </body>
  <script src="./dist/bundle.js"></script>
</html>



class Blog {
	constructor() {
		this.setInitVariables();
		this.registerEvents();
		this.keptSet = new Set();
	}

	setInitVariables() {
		this.blogList = document.querySelector(".blog-list > ul");
	}

	registerEvents() {
		const startBtn = document.querySelector(".load-btn");
		const dataURL = "/data/data.json";

		startBtn.addEventListener("click", () => {
			this.setInitData(dataURL);
		});

		this.blogList.addEventListener("click", ({target}) => {
			const targetClassName = target.className; 
			if(targetClassName !== "keep" && targetClassName !=="unkeep") return;

			const postTitle = target.previousElementSibling.textContent;

			if(targetClassName === "unkeep") {
				target.className = "keep";
				target.innerText = "킵해두기";
				this.keptSet.delete(postTitle);
			} else {
				target.className = "unkeep";
				target.innerText = "킵취소";
				this.keptSet.add(postTitle);
			}

			//내 찜 목록 뷰에 추가.
			this.updateLikedList();
			//dispatcher.emit("CHANGE_LIKE_LIST", {'title' : this.keptSet})

		});

	}

	updateLikedList() {
		const ul = document.querySelector(".like-list > ul");
		let likedSum = "";

		//li태그에 찜리스트를 넣고 한번의 innerHTML을 사용한다.
		this.keptSet.forEach ( (v) => {
			likedSum += `<li> ${v} </li>`;
		})

		ul.innerHTML = likedSum;
	}

	setInitData(dataURL) {
		this.getData(dataURL, this.insertPosts.bind(this));
	}

	getData(dataURL, fn) {
		const oReq = new XMLHttpRequest();
		oReq.addEventListener("load", () => {
			//const list = JSON.parse(JSON.parse(oReq.responseText).body);
			const list = JSON.parse(oReq.responseText).body;
			fn(list);
		});
		oReq.open('GET', dataURL);
		oReq.send();
	}

	insertPosts(list) {
		list.forEach((v) => {
			this.blogList.innerHTML += `
                <li>
                    <a href=${v.link}> ${v.title} </a>
                    <div class="keep">킵해두기</div>
                </li>
            `;
		})
	}
}

export default Blog;