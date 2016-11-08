升级指南
========

## 前言


本来是集中在[Adam](http://www.github.com)文档中的. 后觉篇幅过长, 遂迁于此. 是为P端后台接入[opads](http://opads.intra.ffan.com/)之升级说明.  旨在减少各项目中升级过程中之困扰, 及各种问题之聚集地.

## 修改项目内Ajax请求
因为前端会拆分到自己的域名上, 例如

		padmin.ffan.com 
		padmin.sit.ffan.com 
		padmin.test.ffan.com

会造成两个问题, 第一跨域, 第二路径错误.  
路径错误主要是因为项目内许多接口都是以 `/moon/goodslist` 此种形式存在的.  在新域名里势必返回`404`
这里我们提供新的包, 来发送ajax请求, 在包里面处理地址问题, 减少改动
首先要安装新的包[项目地址](http://work.dianshang.wanda.cn/bp-admin-fe/bp-ajax)

		npm install --save bp-ajax

在app.js中，增加如下 bp-ajax模块

```javascript
import bpAjax from 'bp-ajax';
angular.module('app', [
  uiRouter,
  Common.name,
  Components.name,
  Services.name,
  bpAjax.name
])
```

下面将举例说明
```javascript
// 之前发请求可能长这样
this.$http.post('/moon/goodslist', {id: 1})
// 对结果的处理大概是
	.then(
		response => {
			if (response && 
				response.data && 
				response.data.status == 200) {
				
					console.log(response.data.data.username);
			}
		},
		...
	);
//================= 下面我们看改造后的情况 ==================
// 首先bp-ajax提供了名为 bpAjaxService 的注入
constructor($http, $q, $httpParamSerializerJQLike, bpAjaxService) {...}
// 这里开始发送请求
this.bpAjaxService.post('/moon/goodslist', {id: 1})
	// 注意, 处理结果的方式也发生了变化
	.then(
		// 由此可见 bpAjaxService里已经做了 status == 200, 并直接返回了里面一个层级
		response => { console.log(response.data.username) }
	)
```
Ajax的替换到这里就结束了, [bp-ajax](http://work.dianshang.wanda.cn/bp-admin-fe/bp-ajax) 具体情况可以去项目中查看README


## 验证登录流程
增加了验证用户是否登录的流程, 如果没有登录会跳到登录页, 登录之后会跳转回来.  但这个流程**不是**必须的
首先还是安装包

		npm install --save bp-check-login

接着修改app.js, 在文档中引入安装包 （bp-check-login）

		import checkLogin from 'bp-check-login';


接着修改app.js, 在文档的末尾添加
```javascript
if (process.env.DEBUG) {
  angular.bootstrap(document, ['app']);
} else {
  checkLogin()
    .then(() => {
      angular.bootstrap(document, ['app']);
    })
    .catch(reason => {console.log(reason)});
}
```
由上代码可知, 在验证登录状态后, 手动启动的angular, 于是在 `index.html`就会有相应的修改
原来的代码
```html
<body ng-app="app" ng-strict-di ng-cloak>
    <app>
    </app>
</body>
```
修改为
```html
<body ng-strict-di>
   <app ng-cloak>
   </app>
 </body>
```

## 修改favicon路径
```html
<link rel="shortcut icon" href="https://admin.ffan.com/favicon.ico">
```

## 升级menu和header
原因同Ajax

	"ffan-bp-header": "^2.0.4",
    "ffan-bp-menu": "^2.0.3",

此版本里修复了页面卡死的bug(menu), 样式错乱(header)之类的问题, 精简了发布后的代码(减少体积, 大概50%左右)

注意, 版本号已经到2.x.x, 说明和之前的版本是**不兼容**的. 暂时会以`beta`的版本存在 `npm` 库内, 下一个步骤会说明为什么不兼容, 以及补正办法.

## 添加$env constant
需要在app.js里添加
```javascript
.constant('$env', {
	DEBUG: process.env.DEBUG
})
```
这里修改简单, 影响范围却大. 实际上是对这段代码做了命名变化
```javascript
.constant('$menuConstant', {
	DEBUG: process.env.DEBUG
})
```
原因是除了 `menu` 里面 还有其他的地方在引用此常量, 以判断环境状态. 是为了增加清晰度和可读性.

## 修改 .gitignore
添加 **build** 进.gitignore, build里是deploy时生成的文件夹, 里面是编译的代码, 没有必要进代码库

## 升级bp-admin-skin到最新
```javascript
 npm uninstall bp-admin-skin
 npm install bp-admin-skin
```
## 升级ng-annotate-loader
属于个别情况, 如果报错, 可升级为 `0.2.0` 再做尝试
```javascript
 npm uninstall ng-annotate-loader
 npm install ng-annotate-loader@0.2.0
```

以上