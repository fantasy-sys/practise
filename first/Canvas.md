---
title: Canvas
date: 2023-03-16 15:24:30
tags:
  - Canvas画布
  - note
categorise: 前端
---

浏览器中, 提供一个 canvas 组件 -- 提供画图功能

- 用代码的方式来绘制图形
- 特色: `实时根据数据绘制图形`
  - 比如: 地图 -- 根据数据实时绘制
  - 比如: 大数据展示
  - 比如: 网页游戏

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>canvas画布</title>
    <style>
      #my-canvas {
        width: 300px;
        height: 150px;
        border: 2px solid #bbb;
      }
    </style>
  </head>
  <body>
    <!-- 画布的使用步骤 就跟 window的画图板相同 -->
    <!-- 
      绘制矩形分几步?
      1. 打开画图板 -- 拥有一张画布
      2. 选择矩形  -- 填充矩形 还是 边框矩形
      3. 选择绘制的颜色
      4. 绘制的起始坐标 及 宽高
    -->

    <!-- 参考手册:  -->
    <!-- https://www.runoob.com/tags/ref-canvas.html -->
    <!-- 画图板: 在这里可以画图 -->
    <!-- canvas在网页上呈现时, 被识别为图片 -->
    <canvas id="my-canvas"></canvas>

    <script>
      // 利用JS来实际的绘制图形
      // 1. 获取画布对象
      const c = document.getElementById("my-canvas");
      // 2. 获取画布上 绘制 2d 图形的工具包
      const ctx = c.getContext("2d");
      console.log(ctx);
      ctx.strokeStyle = "red"; //设置笔画的颜色
      // 画非填充的矩形
      // 位置: x,y    宽高: w, h
      ctx.strokeRect(20, 20, 100, 50); //无需单位, 默认px
      //             x    y   宽   高
    </script>
  </body>
</html>
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>canvas</title>
    <style>
      #my-canvas {
        background-color: #eee;
      }
    </style>
  </head>
  <body>
    <!-- canvas被识别为图片, 图片拥有两种宽高 -->
    <!-- 1. 实际宽高: canvas的默认图片比例是 2: 1  例如宽300 高150-->
    <!--  --- 实际宽高可以利用 width 和 height 属性来设置 -->
    <!-- 2. 显示宽高: 通过css设置 -->

    <!-- width和height 设置图片的实际宽高 -->
    <canvas id="my-canvas" width="300" height="300"></canvas>

    <script>
      /** @type {HTMLCanvasElement} */
      var c = document.getElementById("my-canvas");
      var ctx = c.getContext("2d");
      ctx.fillStyle = "green";
      ctx.fillRect(20, 20, 150, 100);
    </script>
  </body>
</html>
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>canvas</title>
  </head>
  <body>
    <canvas
      id="my-canvas"
      width="600"
      height="300"
      style="border: 2px solid gray"
    ></canvas>

    <script>
      var data = [
        { color: "#365af6", value: 80 },
        { color: "#f16191", value: 70 },
        { color: "#fec000", value: 180 },
        { color: "#35d783", value: 280 },
        { color: "#24d4e1", value: 10 },
        { color: "#0eade4", value: 120 },
      ];

      //获取画布
      /** @type {HTMLCanvasElement} */
      const c = document.getElementById("my-canvas");
      const ctx = c.getContext("2d");

      data.forEach((item, index) => {
        const { value, color } = item;
        // 设置填充色
        ctx.fillStyle = color;

        // 序号 * (每个宽 + 间距宽) + 初始的间距
        var w = 70;
        var space = 10;
        var x = index * (w + space) + space;
        var y = 300 - value;
        ctx.fillRect(x, y, w, value);
      });
    </script>
  </body>
</html>
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>渐变色</title>
  </head>
  <body>
    <canvas
      id="my-canvas"
      width="300"
      height="300"
      style="border: 1px solid red"
    ></canvas>

    <script>
      /** @type {HTMLCanvasElement} */
      var c = document.getElementById("my-canvas");
      var ctx = c.getContext("2d");

      // 渐变色:
      // 4个参数
      // 起始坐标: x,y - 0,0 左上角
      // 结束坐标: x,y - 0,50 左下角
      var co = ctx.createLinearGradient(0, 0, 250, 200);
      // 类似透明度: 从0 ~ 1 的过渡, 渐变的进度
      // 为进度 添加结束时的 颜色
      co.addColorStop(0, "black"); //起始-黑色
      co.addColorStop(0.3, "green");
      co.addColorStop(0.5, "orange");
      co.addColorStop(0.7, "blue");
      co.addColorStop(1, "purple"); //结束-

      ctx.fillStyle = co;
      ctx.fillRect(0, 30, 250, 200);
    </script>
  </body>
</html>
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>绘制文字</title>
  </head>
  <body>
    <canvas
      id="my-canvas"
      width="300"
      height="300"
      style="border: 1px solid gray"
    ></canvas>

    <script>
      /** @type {HTMLCanvasElement} */
      var c = document.getElementById("my-canvas");
      var ctx = c.getContext("2d");

      var co = ctx.createLinearGradient(0, 0, 100, 50);
      co.addColorStop(0, "blue");
      co.addColorStop(0.5, "purple");
      co.addColorStop(1, "brown");

      ctx.strokeStyle = co;
      ctx.fillStyle = co;

      // 设置字体大小 和 字体等...
      ctx.font = "20px 微软雅黑";
      // 参数1: 文本
      // 参数2和3: 文字左下角的坐标
      ctx.fillText("Hello World!", 0, 20);

      ctx.font = "30px 幼圆";
      ctx.strokeText("你好,世界!", 0, 150);
    </script>
  </body>
</html>
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>弧形</title>
  </head>
  <body>
    <canvas
      id="my-canvas"
      width="400"
      height="400"
      style="border: 1px solid gray"
    ></canvas>

    <script>
      /** @type {HTMLCanvasElement} */
      var c = document.getElementById("my-canvas");
      var ctx = c.getContext("2d");

      // 参数顺序: 圆心x  圆心y  半径  起始弧度
      ctx.arc(100, 100, 50, 0, Math.PI / 2); //  1π = 180°
      ctx.lineTo(100, 100);
      ctx.stroke();

      ctx.fillStyle = "blue";
      ctx.fill();

      // 画线: 选择起点 -> 画线 -> 填充
      ctx.moveTo(10, 10); // 坐标 10, 10
      ctx.lineTo(100, 10); // 把线移动到
      ctx.stroke(); //画线

      ctx.lineTo(10, 100);
      ctx.lineTo(10, 10);
      ctx.stroke();
      ctx.fill();
    </script>
  </body>
</html>
```
