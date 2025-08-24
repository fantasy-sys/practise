---
title: Express
date: 2023-03-16 16:08:50
tags:
  - Express
  - note
categorise: 前端
---
# Express服务器

> 如何解决跨域问题

搭建Express服务器:

- 创建文件夹: my-server
- 初始化为npm管理的项目包: `npm init -y`
- 安装express模块: `npm i express`
- 安装nodemon: `npm i -g nodemon`



> 苹果电脑: 执行所有脚本, 都要在前面加 单词 `sudo`代表是管理员权限
>
> 再输入电脑密码

***

什么是跨域?

> 浏览器的`同源策略`要求: 在网页中使用`JS`请求数据时,只能向同一来源的服务器请求
>
> - 同一个协议,同一个端口,同一个域名
>   - 格式:协议//端口:域名

在实际开发时,为了缓解服务器的压力,往往会拆分成多个服务器存放网站资源

***

前端人员在开发时, 最常见的就是跨域问题,解决方案:

- CORS: 由`服务器`来解决跨域,前端人员无需任何操作
  - 前端必须会
- PROXY: 代理方案 -- 适合`服务器人员`无法用CORS解决跨域的场景
- JSONP: 使用PHP服务器 和 node.js 没关系

## CORS

只需要安装一个cors模块,然后嘉爱到服务器上

服务器就会自动允许跨域访问, 让浏览器不要阻止跨域

安装方式 `npm i cors` 在`项目目录`下执行

``` js

const express = require('express')
// 引入cors模块, 前提: npm i cors 安装
const cors = require('cors')

const app = express()

// 使用 cors 模块: 自动解决跨域

// 问题: 允许所有来源的访问
// 跨域本身是为了安全, 不允许不明来源的访问, 全都允许不安全
// app.use(cors())

// 白名单
// 测试: 用 http://localhost:5500/public/index.html 会报错
// 用 http://127.0.0.1:5500/public/index.html 不会报错
app.use(cors({
  // 数组中书写 允许的来源
  origin: ['http://127.0.0.1:5500']
}))

app.listen(3000, () => {
  console.log('服务器已开启, 端口3000')
})

// 设置静态托管文件夹:  存放html css js 之类的前端页面的
app.use(express.static('public'))

// 接口: 通过 localhost:3000/emps 访问
app.get('/emps', (req, res, next) => {
  res.send(['泡泡', '铭铭', '亮亮', '世宇'])
})


// 启动方式有两种:
// 产品阶段: node app.js
// -- 特点: 代码有修改时, 必须重启服务器才生效

// 开发阶段: nodemon app.js
// -- 特点: 使用nodemon模块启动, 一旦代码有修改会`自动重启`
// -- 注意1: 需要全局安装此模块  npm i -g nodemon
// -- 注意2: 此方式不适合上线到云服务器, 不适合产品

// 必须用 cmd 工具执行, 这是脚本的使用要求
// 不允许用 powershell , 此工具默认不支持脚本
```

***

## 代理服务器

> 利用服务器之间交互数据, 没有跨域限定的特点

***

制作代理服务器

- 创建文件夹 `proxy-server`

- 在文件夹下执行npm初始化操作 `npm init -y`

- 执行安装express 和 代理模块的命令 `npm i express express-http-proxy`

- 开始书写代码

- ``` js
  const express = require('express')
  const proxy = require('express-http-proxy')
  // 安装跨域cors模块: npm i cors
  const cors = require('cors')
  const app = express()
  app.listen(8000, () => {
      console.log('服务器已开启,8000端口监测中...')
  }) 
  app.use(cors())  // 解决 浏览器访问代理服务器时的跨域
  app.use('', proxy)
  
  ```

***

# 文件上传

安装三个模块`express,cors,multer(负责文件上传)`
​	`npm i express cors multer`
``` js
const app = express()
app.use(cors()
// 静态文件夹: 代表可以通过服务器访问的
app.use(express.static('public'))
// 允许通过服务器访问 保存上传文件的文件夹
app.use(express.static('upload'))

// nodemon app.js
app.listen(3000, () => {
    console.log('服务器已开启')
})


// 文件上传模块: multer
// 快捷键 req
const multer = require('multer')

// 创建1个负责文件上传操作的对象
var upload = multer({
  // 配置项,按 ctrl + i 看提示
  // destination缩写: 地址
  dest: 'upload/', // 此路劲相对服务器根目录. 捞的方法
  
  // storage: 可以详细的对上传文件进行自定义设置
  storage: multer.diskStorage({
      destination: 'upload',  // 存放的位置
      // 携带三个参数
      // file: 当前上传的信息
      // cb: callback缩写,回调函数 -- 用于放回要存放到upload文件夹下的文件名
      filename(req,file,cb) { 
      	// 参数1: 代表是否有错误, null-- 没有
        // 参数2: 代表存放到upload中的文件名
        // cb(null,file.originalname)
         
        // 截取源文件名中的后缀部分,例如 .jpg .png .txt
        // 最后一个 . 的序号
        var dian_index = file.originalname.lastIndexOf('.')
        // substr: 从指定序号开始截取字符串
        var ext = file.originalname.substr()
          
        // uuid.v4 : 第四种生成唯一标识的方案,最常用
        cb(null, uuid.v4() + ext)
      }
      
  })
})

.......

// 添加上传接口
// 注意1: 必须采用post 方式来接受
// 参数1: 接口地址 -- localhost:3000/upload
// 参数2: 把接收的数据用 upload 处理
// --- single:  获取单文件上传的信息
// --- avatar: 自定义的, 代表上传的文件对应的属性名,前端设置
// ---------- <input type ="file" name="avatar" />
app.post('/upload', upload.single('avatar'), (req, res) => {
  // 经过upload处理后,req会受到相关的文件信息
  console.log(req.file)
  res.send(req.file)
})

/* 步骤: 
    1. 下载安装: multer
    2. 用multer 创建上传对象   --- 配置文件的存储位置
    3. 上传接口中,用multer 对象对文件做处理
*/
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0"
    />
    <title>首页</title>
  </head>
  <body>
    <h1>体验上传服务</h1>
    <!-- 原生HTML的上传操作 -->
    <!-- form表单: 用于向服务器提交信息 -->
    <!-- action: 提交到的服务器接口地址 -->
    <!-- method: 代表请求类型, 上传服务要求必须post -->
    <!-- enctype: 编码类型 -- 文件属于二进制文件, 必须用multipart/form-data -->
    <!-- target: 目标, 代表上传后的信息展示的目标; 默认值是当前页 -->
    <form
      action="http://localhost:3000/upload"
      method="post"
      enctype="multipart/form-data"
      target="showMsg"
    >
      <!-- type=file :代表上传类型; name的值与后台接口要对应 -->
      <input type="file" name="avatar" />
      <button>上传</button>
    </form>

    <!-- 上传完毕后, 默认会自动显示上传的接口, 页面会跳转 -->
    <!-- 可以利用 iframe 局部呈现上传结果 -->
    <iframe name="showMsg" frameborder="1"></iframe>

    <!-- 注意: 不要用 liveserver,  会因为上传后 页面内容变化 而自动刷新页面 -->
  </body>
</html>

```

***

# 单文件拖拽

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0"
    />
    <title>拖拽上传</title>
    <style>
      #box {
        width: 200px;
        height: 200px;
        background-color: #ccc;
      }
        .percent {
            width: 300px;
            height: 30px;
            border-radius: 10px;
            overflow: hidden;
            background-color: #eee
        }
        .percent>div {
            background-color: orange;
            height: 100%;
            width: 0;
            transition: 0.1s
        }
    </style>
  </head>
  <body>
    <div id="box"></div>
    <button>上传</button>

    <img src="" alt="" height="300">
      
    <!--显示进度条-->
      <div class="percent">
      	<div></div>
      </div>
      
    <script src="./jquery.min.js"></script>
    <script>
      // 公共区域制作一个变量, 用于存储上传的文件信息
      let file = null

      // box要侦测 `领空` 上方是否有拖拽元素路过 -- 允许其`降落`
      // --- 默认操作是: 不允许其他元素`降落`
      $('#box')
        .on('dragover', function (e) {
          console.log('dragover: 有元素路过领空')
          e.preventDefault() //阻止默认操作: 不允许降落
        })
        // drop: 放下
        .on('drop', function (e) {
          // 默认会在新标签中打开图片
          e.preventDefault() //阻止默认的拒绝操作
          console.log('降落:', e)
          const files = e.originalEvent.dataTransfer.files
          console.log(files)
          // 读取第一个元素的名字, 放到box中显示
          $(this).html(files[0].name)
          file = files[0] // 文件信息保存到公共的变量
        })

      // 上传按钮
      $('#box+button').click(function () {
        if (!file) return alert('必须拖拽文件后, 才能上传!!')

        // 把文件信息保存到 FormData 对象中, 利用ajax上传
        var fd = new FormData()
        // 添加要上传的文件
        fd.append('avatar', file)

        $.ajax({
          url: 'http://localhost:3000/upload',  // 接口地址
          data: fd,  // 发送的数据
          type: 'post',  // 请求方式
          contentType: false,  // 不允许更改数据的内容类型; 默认会自动改成文本
          processData: false,  // 不允许对数据自动编码, 默认会吧数据当做文本编码
          success(res) {
            console.log('上传完毕',res)
            // filename: 保存在 upload 文件夹中的文件名
            $('img').prop('src',`http://localhost:3000/${res.filename}`)   // 在页面中显示图片 上传哪个,显示哪个
          },
          // xhr: 可以监听网络操作的过程
          xhr() {
              var xhr = new XMLHttpRequest()
              // upload: 监听上传过程
              // progress: 上传进度变化时,触发的事件
              xhr.upload.addEventListener('progress',e=> {
                  // 总大小 当前已加载大小
                  const {total, loaded} = e 
                  // 计算出完成的百分比
                  var percent = (loaded / total).toFixed(2) * 100 + '%'
                  console.log(percent)
                  
                  // 进度条显示一步一步走
                  $('.precent>div').css('width',percent)
              })
              return xhr
          }
        })
      })
    </script>
  </body>
</html>

```

## 多文件拖拽

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0"
    />
    <title>多文件-拖拽</title>
    <style>
      #box {
        width: 300px;
        height: 200px;
        overflow: auto;
        background-color: #bbb;
      }
    </style>
  </head>
  <body>
    <div id="box"></div>
    <button>上传</button>

    <script src="./jquery.min.js"></script>
    <script>
      let files = null

      $('#box')
        .on('dragover', function (e) {
          e.preventDefault()
        })
        .on('drop', function (e) {
          e.preventDefault()
          files = e.originalEvent.dataTransfer.files
          console.log(files)
          // 观察发现, files的原型是 FileList, 其中没有forEach方法
          // 所以只能用 for..of 来遍历
          $('#box').empty() //先清空, 防止多次操作累加
          for (const file of files) {
            $('#box').append(`<div>${file.name}</div>`)
          }
        })

      $('#box+button').click(function () {
        var fd = new FormData()
        // 遍历添加
        for (const file of files) {
          // 不会因为参数1相同而覆盖
          fd.append('photos', file)
        }

        $.ajax({
          url: 'http://localhost:3000/upload_duo',
          type: 'post',
          processData: false,
          contentType: false,
          data: fd,
          success(res) {
            console.log(res)
          },
        })
      })
    </script>
  </body>
</html>

```


***

# 生成唯一标识(uuid)

```js
const uuid = express('uuid')
```

## 数据库连接池
```js
const mysql = require('mysql')
const pool = mysql.createPool({
  host: '127.0.0.1',
  port: '3306',
  user: 'root',
  password: '',
  database: '数据库名称',
  connectionLimit: 15,  // 最大同时连接数量
  multipleStatements: true,  // 是否允许多个查询
})
module.exports = pool
```

