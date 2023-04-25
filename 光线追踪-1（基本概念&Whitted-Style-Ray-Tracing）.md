# 为什么要光线追踪
## 光栅化存在什么问题
- 无法实现软阴影（光源不是严格点光源时）
![在这里插入图片描述](https://img-blog.csdnimg.cn/be267c7fe78d4532b3edbe0b83539c0d.png)

- 无法解决光线反射超过一次的情况
![在这里插入图片描述](https://img-blog.csdnimg.cn/93bc15ba6ddd4e6cbc95f1d1892a7098.png)
- 相对来说光照效果的质量低
![在这里插入图片描述](https://img-blog.csdnimg.cn/5dd7ceada7584e27838a2ba76d269f94.png)
## 光线追踪的特点
- 准确
- 慢（相对光栅化）

![在这里插入图片描述](https://img-blog.csdnimg.cn/9d0f36f93ce64016b9b54502a575c26b.png)

# 什么是光线追踪
## 光线的基本假设
1. 光线沿直线传播（x）
2. 光线在传播的过程中相互不干扰（x）
3. 光线从光源传播到眼睛，其物理特性在路径反转的情况下相同

## 光线追踪的基本原理
1. 从相机沿着每个像素，向真实世界看去，找到其相交的物体
2. 计算该物体的实际着色
![在这里插入图片描述](https://img-blog.csdnimg.cn/8dee2cb5871344da9f23d8f1c3481f1f.png)

# 最最基础的光线追踪（Whitted-Style Ray Tracing）
从上图可以看见，只考虑光线的一次反射，就是Blinn Phong模型，下面我们要介绍一个基础的光追模型Whitted-Style Ray Tracing。
## Whitted-Style Ray Tracing 做了啥？
1. 考虑了Reflected Ray
![在这里插入图片描述](https://img-blog.csdnimg.cn/bd44a2906c9a42b585b1b44c74ea15c0.png)

2. 考虑了Refracted Rays
![在这里插入图片描述](https://img-blog.csdnimg.cn/45f9dbd0b1dd4f3dbfa5e69c1a8e0a88.png)
3. 递归计算

***伪代码***
```
for pixel in image
	for triangle in object
		ray -> direct light
		ray -> reflected ray
			 for triangle in object
		ray -> refracted rays
			for triangle in object
```
![在这里插入图片描述](https://img-blog.csdnimg.cn/c760d238fdd84b75be10a054eee26ae9.png)
***so！！** 如何判断一个光线与三角网的相交情况？？*
##  我们怎么肝
### 光线-物体（Triangle Mesh）相交
1. 先对光线和三角形所在的平面求交
2. 判断交点是在三角形内还是外
![在这里插入图片描述](https://img-blog.csdnimg.cn/fb598746e5ff437e90a5971a6103d0cb.png)

### 存在的问题
- 慢
（判断次数：像素数 x 三角形数 x 碰撞数）
	（判断难度：每一次均须进行光线与三角形的相交判断）

# 如何变得更快 - Bounding Volumes
## 什么是 Bounding Volumes
一个包围住物体的盒子
![在这里插入图片描述](https://img-blog.csdnimg.cn/aa72f7fee093416fa9f1b8a9ca7aa143.png)
## 使用方式 & 优点
1. 使用：先进行包围盒的相交判定，如果相交再和其内的三角网进行判定
2. 优点：如果和物体的包围盒不相交，避免了大量的无效计算

## 如何划分 Bounding Volumes
### Uniform grids
#### How To Use
1. Build Acceleration Grid
![在这里插入图片描述](https://img-blog.csdnimg.cn/382fb566a591477f8f0fb86f47d45cc0.png)
2. Ray-Scene Intersection
![在这里插入图片描述](https://img-blog.csdnimg.cn/2a214bb0892f4c6192d3d2f8753c7e56.png)
#### Problems
1. 格子太大：相当于没有加速效果
![在这里插入图片描述](https://img-blog.csdnimg.cn/eb17bb2a3c3346d3a98483a715929ce8.png)


2. 格子太小：不必要的网格遍历变相导致效率下降
![在这里插入图片描述](https://img-blog.csdnimg.cn/b7c270dc803f4b3dbaad41afafd1f275.png)
3. object分布不均匀导致格子难以划分
![在这里插入图片描述](https://img-blog.csdnimg.cn/a54b86ecfa1f4378a808a356f1c1ae43.png)

### Spatial partitions(KD-Tree)
1. Oct-Tree
2. KD-Tree
3. BSP-Tree

![在这里插入图片描述](https://img-blog.csdnimg.cn/3a77739b4c4840a6a1f7b20c58a71284.png)
![在这里插入图片描述](https://img-blog.csdnimg.cn/9ab0fbc08c8c43138a6876b10b344c1c.png)
#### 问题
1. 一个三角形可能会属于多个叶子节点
2. 进行空间划分的过程中需要对每个包围盒和三角形的相交判定（难）
### Object partitions & Bounding Volume Hierarchy(BVH)
![在这里插入图片描述](https://img-blog.csdnimg.cn/6f1e3df46004432c87c8841ba0506801.png)

#### 优点
1. 每个三角形只会属于一个包围盒
2. 根据范围内的三角形，可以直接算出包围盒的大小，避免了相交判断


# 参考资料
- [Games 101](https://www.bilibili.com/video/BV1X7411F744/?vd_source=948b7d750e0ede3dea40c266756c3da3)