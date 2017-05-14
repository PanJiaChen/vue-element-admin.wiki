## iconfont
本项目中的图标用的是阿里的iconfont， 但它暂时还不支持将自己的项目对外公开，所以只能先用图片的形式展现。

![iconfont](https://github.com/PanJiaChen/vue-element-admin/blob/master/documentImg/iconfont.png)

## windows运行须知
1.windows环境下node-sass下载安装不成功问题 

* [参考1](https://github.com/PanJiaChen/vue-element-admin/issues/25)
* [参考2](https://github.com/PanJiaChen/vue-element-admin/issues/24)

2.NODE_ENV不是内部或外部命令 
已使用cross-env解决兼容性问题

* [参考1](https://github.com/PanJiaChen/vue-element-admin/issues/25)
* [参考2](https://github.com/PanJiaChen/vue-element-admin/issues/21)

## mock
本项目目前所有接口使用mock.js模拟，如使用后端api，可在main.js移除
```
import './mock/index.js'; // 使用api请求时请将此行删除
```
## 跨域问题
Access-Control-Allow-Origin 报错，还是怎么解决跨域问题，这类问题请自行google。跨域问题涉及到的东西比较多，而且大部分时后端问题，所有请自行解决。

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

## 生产环境assetsPublicPat与staticPath调整
该项目目前使用的是history的路由模式，当部署到服务器上时，请自行根据自己需求调整。
目录 config/index.js

## 富文本tinymce须知
改项目目前使用的富文本tinymce目前没有使用import方式加载，使用script方式引入。如需不要可在index.html页面移除tinymce的引入，并删除static目录下tinymce整个文件夹。