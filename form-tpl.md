### richtext类型：
```
npm install textangular --save
npm install font-awesome --save (如果项目中有引入font-awesome，此步略过)
```

app.js中引入

```
import 'textangular'
import 'textAngular/dist/textAngular-sanitize'
import 'textAngular/dist/textAngular.css'
import 'font-awesome/css/font-awesome.min.css'(如果项目中有引入font-awesome，此步略过)

angular.module('app', ['textAngular'])
```
