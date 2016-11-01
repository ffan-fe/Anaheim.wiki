升级指南
========

## 前言


本来是集中在[Adam](http://www.github.com)文档中的. 后觉篇幅过长, 遂迁于此. 是为P端后台接入[opads](http://opads.intra.ffan.com/)之升级说明.  旨在减少各项目中升级过程中之困扰, 及各种问题之聚集地.

## 关于index.html的修改
原因是需要加入登录检测的流程
```html
<body ng-app="app" ng-strict-di ng-cloak>
    <app>
    </app>
</body>
```
To
```html
<body ng-strict-di>
   <app ng-cloak>
   </app>
 </body>
```
 修改favicon路径
```html
<link rel="shortcut icon" href="https://admin.ffan.com/favicon.ico">
```



## 关于API请求的修改

### 添加新的依赖 bp-utils
主要依赖其中的 **API Service**, 原包里大部分组件类的代码将会迁移至[fancyui](http://www.fancyui.com).  此步骤会涉及大量Ajax请求代码的变化, 下面将详细说明

由于分离发版, 申请的域名如下

		padmin.ffan.com 
		padmin.sit.ffan.com 
		padmin.test.ffan.com
		
接入发版系统的项目, 入口以环境之异同将变为以上域名中的某一个, 导致访问路径错误, 下面开始举例
```javascript
// 之前发请求可能长这样
this.$http.post('/moon/api', {id: 1})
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
	)
```
修改为
```javascript
// 发请求
this.bpApi.post('/moon/api', {id: 1})
// 处理结果
	.then(
		response => {
			console.log(response.data.username);
		}
	)
```
由上例可见, 工具内部处理了状态等信息, 错误情况直接返回 *angular* 的 *response*. 在 *status* 非 `200` 时 返回 `response.data`  

## 关于app.js的修改

### 添加依赖
```javascript
import bpUtils from 'bp-utils';
import checkLogin from 'bp-check-login';
```
之前已经对 *bp-utils* 有依赖的一定要注意, 这是个不兼容版本,  大部分组件已经挪到[fancyui](http://www.fancyui.com)里了, 原来的 *Api* 也升级为新的版本, 第一节就是此说明. 

### 添加登录检查流程
*bp-check-login* 是登录检查, 下面是针对此功能的修改示例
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
添加至文档最后.

注意, 在某些系统中此流程不是必须的.  比如在 **admin.ffan.com**下的项目. 因为登录环节实际发生在 **admin.ffan.com/login/index** 请求数据时, 实际上已经带有登录信息了.

## 修改 .gitignore
添加 **build** 进.gitignore, build里是deploy时生成的文件夹, 里面是编译的代码, 没有必要进代码库


## 升级一些包
- bp-admin-skin
- ng-annotate-loader
- ffan-bp-menu
- ffan-bp-header

skin版本一般都是latest, 直接升级就可以了
ng-annotate-loader 如果报错则升级为0.2.0

注意这两个是不兼容版本, 老项目维持不动
ffan-bp-menu   ^2.0.0
ffan-bp-header ^2.0.0
