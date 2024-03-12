```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      body {
        width: 100%;
        height: 100vh;
        background-color: #000;
        display: flex;
        justify-content: center;
        align-items: center;
      }
      main {
        display: flex;
      }
      main div {
        width: 300px;
        height: 300px;
        background-color: #1c1c1f;
        margin-right: 10px;
        border: 1px solid rgba(255, 255, 255, 0.1);
        border-radius: 4px;
        position: relative;
        overflow: hidden;
      }
      .light::after {
        content: '';
        width: 200px;
        height: 200px;
        background-color: #fff;
        filter: blur(100px);
        border-radius: 50%;
        z-index: 1;
        position: absolute;
        top: var(--top);
        left: var(--left);
      }
    </style>
  </head>
  <body>
    <main>
      <div></div>
      <div></div>
      <div></div>
    </main>
  </body>
  <script>
    const boxs = document.querySelectorAll('main div')

    boxs.forEach((box) => {
      box.addEventListener('mousemove', (e) => {
        // 获取鼠标的位置
        const { clientX, clientY } = e
        // 获取盒子的位置
        const { x, y } = box.getBoundingClientRect()
        // 设置光晕相对盒子的位置
        const offsetX = clientX - x
        const offsetY = clientY - y
        const top = offsetY - 100
        const left = offsetX - 100
        box.classList.add('light')
        box.style.setProperty('--top', `${top}px`)
        box.style.setProperty('--left', `${left}px`)

        // 设置 3D 旋转
        const maxXRotation = 10 // X 最大旋转角度
        const maxYRotation = 10 // Y 最大旋转角度

        // 300 为 box 宽度
        const rangeX = 300 / 2 // X 轴旋转范围
        const rangeY = 300 / 2 // Y 轴旋转范围

        // 根据鼠标在 Y 上的位置计算绕 X 的旋转角度
        const rotationX = ((offsetY - rangeY) / rangeY) * maxXRotation
        // 根据鼠标在 X 上的位置计算绕 Y 的旋转角度
        const rotationY = -1 * ((offsetX - rangeX) / rangeX) * maxYRotation
        box.style.transform = `perspective(1000px) rotateX(${rotationX}deg) rotateY(${rotationY}deg)`
      })
      box.addEventListener('mouseleave', () => {
        box.classList.remove('light')
        box.style.transform = `perspective(1000px) rotateX(${0}deg) rotateY(${0}deg)`
      })
    })
  </script>
</html>
```



https://github.com/Felix-Prince/Felix-Prince.github.io/assets/11346690/0d08e531-fc1e-4d90-8cab-125dac4c0bc7




