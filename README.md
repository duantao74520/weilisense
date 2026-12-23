# 维力传感 WeiliSense 官网

武汉维力传感科技有限公司的产品展示网站：六维力、扭矩、三维力、单维力与压力传感器，共 37 款产品，每款均可在网页中三维查看。

**在线访问：<https://duantao74520.github.io/weilisense/>**

<img src="img/render-wl-lgra82.webp" width="520" alt="WL-LGRA82 六维力传感器" />

## 页面

| 页面 | 内容 |
|---|---|
| [首页](https://duantao74520.github.io/weilisense/) | 人形机器人全身力觉感知演示、产品系列、六维力传感器选型 |
| [产品中心](https://duantao74520.github.io/weilisense/products/index.html) | 五大系列、37 款产品，含三维模型；有公开资料的型号附技术参数与安装尺寸 |
| [行业应用](https://duantao74520.github.io/weilisense/applications.html) | 人形机器人、工业机器人、生物医疗、半导体制造、智能衡器、特种装备 |
| [关于我们](https://duantao74520.github.io/weilisense/about.html) | 公司介绍、企业文化、发展历程 |
| [新闻动态](https://duantao74520.github.io/weilisense/news.html) | 公司荣誉与行业展会 |
| [加入我们](https://duantao74520.github.io/weilisense/careers.html) | 招聘岗位 |

## 部署到自己的服务器

见 [部署教程](DEPLOY.md)：包含 Nginx、Windows IIS 和对象存储三种方式，以及域名、HTTPS、上线检查和回退。

## 关于本仓库

- `gh-pages` 分支存放打包生成的网页文件，由发布脚本自动更新，请勿直接修改，否则下次发布时会被覆盖。
- 三维展示使用 [Three.js](https://threejs.org/)，网站使用 [Vite](https://vite.dev/) 打包。浏览器不支持 WebGL 时，会改为显示静态图片。

## 说明

- 产品参数以出厂规格书为准，结构设计请以正式图纸为准。
- 机器人三维模型由本公司根据实物照片制作，传感器安装位置为示意。
- 除第三方开源组件外，网站内容版权归武汉维力传感科技有限公司所有。
