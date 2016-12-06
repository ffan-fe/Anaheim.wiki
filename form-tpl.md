### richtext类型：
```
npm install textangular --save
npm install ffan-font-awesome --save (如果项目中有引入font-awesome，此步略过)
```

app.js中引入

```
import 'textangular'
import 'textAngular/dist/textAngular-sanitize'
import 'textAngular/dist/textAngular.css'
import 'ffan-font-awesome/css/font-awesome.css'(如果项目中有引入font-awesome，此步略过)

angular.module('app', ['textAngular'])
```
