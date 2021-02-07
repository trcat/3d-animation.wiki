Welcome to the 3d-animation wiki!

本 wiki 主要记录学习项目过程中的知识要点

## 知识要点

1. [perspective](https://developer.mozilla.org/zh-CN/docs/Web/CSS/perspective)：设定用户到 `z=0` 到距离。通常通过设定该属性，实现深度效果。
    - `word.html` 通过该属性控制文字在相同转动角度下的转动幅度效果。该属性值越小，转动幅度就会越大，因为用户到 `z=0` 到距离近。

1. [transform-origin](https://developer.mozilla.org/zh-CN/docs/Web/CSS/transform-origin): 可通过该属性设定变换原点。默认情况下原点在元素的中心位置

1. [translate3d(x,y,z)](https://developer.mozilla.org/zh-CN/docs/Web/CSS/transform-function/translate3d()): 从x、y、z轴到方向进行平移。x越大越靠右，y 越大越靠下，z 越大离用户就越近。

1. [rotate3d(x,y,z,a)](https://developer.mozilla.org/zh-CN/docs/Web/CSS/transform-function/rotate3d()): 通过 x、y、z轴设定坐标点，原点与该点连接成轴，元素依赖该轴，根据指定的角度进行旋转。如果指定的角度为正数，则按照z轴的方向，向里进行旋转。

1. [transform-style](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-style): 值设置为 `preserve-3d`，使得该元素的子元素位于3d空间