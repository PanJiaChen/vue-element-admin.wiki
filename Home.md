## iconfont
本项目中的图标用的是阿里的iconfont， 但它暂时还不支持将自己的项目对外公开，所以只能先用图片的形式展现。

![iconfont](https://github.com/PanJiaChen/vue-element-admin/blob/master/documentImg/iconfont.png)

## windows运行须知
1.windows环境下node-sass下载安装不成功问题 

* [参考](https://github.com/PanJiaChen/vue-element-admin/issues/25)
* [参考2](https://github.com/PanJiaChen/vue-element-admin/issues/24)

2.NODE_ENV不是内部或外部命令 
已使用cross-env解决兼容性问题

* [参考](https://github.com/PanJiaChen/vue-element-admin/issues/25)



## babel-polyfill
本项目暂时没有兼容性需求，如有兼容性需求可自行使用babel-polyfill。
在Node/Browserify/webpack中使用
```shell
npm install --save babel-polyfill //下载依赖
```
在入口文件中引入
```javascript
import 'babel-polyfill';
// 或者
require('babel-polyfill');//es6
```
在webpack.config.js中加入babel-polyfill到你的入口数组：
```javascript
module.exports = {
    entry:["babel-polyfill","./app/js"]
}
``` 
具体可参考 [link](https://babeljs.io/docs/usage/polyfill/)