# js

> javascript 관련

## js 명세

* ES5 (ECMAScript 5) : 기존에 사용되던 js
* ES6 (ECMAScript 2015) : ie 에서 대부분의 명세를 지원안함 (ie11도 마찬가지), babel 이나 polyfill 같은거 써야함
  * 브라우저별 지원 현황 : <http://kangax.github.io/compat-table/es6/>
* ES7 (ECMAScript 2016)
* ES8 (ECMAScript 2017)
* 참고 : 바벨에 설명잘되어있음. <https://babeljs.io/>

## js 모듈

* 참고 : <http://d2.naver.com/helloworld/2809766> `모듈` 부분
* 웹팩과 바벨의 관계 : <https://github.com/FEDevelopers/tech.description/wiki/(ES6)-webpack%EA%B3%BC-Babel%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%98%EC%97%AC-ES6-%EA%B0%84%EB%8B%A8%ED%95%9C-%EC%82%AC%EC%9A%A9%ED%99%98%EA%B2%BD-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0>

### 웹팩

* 참고 : <http://d2.naver.com/helloworld/0239818>
* getting-started : <https://webpack.js.org/guides/getting-started/#basic-setup>

## nodejs (npm)

* 웹서버 구동 : <https://webisfree.com/2017-10-30/nodejs%EB%A1%9C-%EA%B0%84%EB%8B%A8%ED%95%9C-%EC%9B%B9%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95-%EB%B0%8F-%EC%98%88%EC%A0%9C%EB%B3%B4%EA%B8%B0>
* express 로 웹서버 구동 : <https://velopert.com/294>

### nodejs > babel > 바벨 구조

* nodejs > `npx webpack` 으로 웹팩cli 호출
  * nodejs 는 CommonJS 명세(`require`/`module.exports`)의 모듈구문만 지원함.
  * (`babel` 을 사용해서 트랜스파일링 하는 경우에는 `import` 구문 사용가능)
* webpack > `webpack.config.js` 에서 `babel-loader` 설정해서 js파일을 babel-loader로 처리
  * `webpack.config.js`
    ```js
    const path = require('path');
    const CleanWebpackPlugin = require('clean-webpack-plugin');

    module.exports = {
        entry: {
            promise: './babel-src/promise.js'
        },
        plugins: [
            new CleanWebpackPlugin()
        ],
        output: {
            filename: '[name].js',
            path: path.resolve(__dirname, 'final-dist')
        },
        module: {
            rules: [
                {
                    test: /\.m?js$/,
                    exclude: /(node_modules|bower_components)/,
                    use: {
                    loader: 'babel-loader',
                    options: {
                        configFile: './babel.config.js'
                    }
                    }
                },
                {
                    test: /\.css$/,
                    use: [
                        'style-loader',
                        'css-loader'
                    ]
                },
                {
                    test: /\.png$/,
                    use: [
                        'file-loader'
                    ]
                }
            ]
        }
    };
    ```
* babel > `babel.config.js` 에서, `useBuiltIns` 설정해서, 폴리필이 최종 배포되는 js에 포함되도록함
  * babel에서 제공하는 트랜스파일링은 import 등의 모듈구문만 빼고 다른 것들은 다 트랜스파일링 됨.
  * Promise 등의 기능은 트랜스파일링이 아니라, 폴리필로 처리함.
  * `babel.config.js` 설정
    ```js
    const presets = [
        [
        "@babel/env",
        {
            targets: {
            ie: "8",
            //edge: "17",
            //firefox: "60",
            chrome: "67",
            //safari: "11.1",
            },
            useBuiltIns: "usage",
            corejs: 3
        },
        ],
    ];
    
    module.exports = { presets };
    ```

## 경향

* 참고 : <http://d2.naver.com/helloworld/2809766>
* 참고 : <http://han41858.tistory.com/3>

## 코드 스니펫

* <https://codepen.io/>
* <https://jsfiddle.net>

## promise

* <http://programmingsummaries.tistory.com/325>
* ie는 promise 기능을 지원하지 않음
  * ES5 에서 promise 기능을 사용할 수 있는 외부 라이브러리 Bluebird 를 사용해야함
  * <http://bluebirdjs.com/docs/getting-started.html>
  * <https://stackoverflow.com/questions/36016327/how-to-make-promises-work-in-ie11>

## VSCODE

> js 개발할때, 편해보여서 한번 써보기로함.

* <https://code.visualstudio.com/>
* 패키지
  * <https://brendaniel.github.io/2017/10/18/VSCode-%EC%B6%94%EC%B2%9C-%ED%8C%A8%ED%82%A4%EC%A7%80/>
  * <https://www.vobour.com/book/view/ppwoS3MxGzSs5LxsA>
* 마크다운 관련 : <https://code.visualstudio.com/Docs/languages/markdown>

## linter

* 참고 : <https://subicura.com/2016/07/11/coding-convention.html>
* eslint vue개발용 설정 : <https://github.com/vuejs/eslint-config-vue>