# 班级相册网站完整部署指南

## 项目概述

本项目是一个响应式班级相册网站，支持在移动设备和微信浏览器中查看视频内容。网站采用原生HTML、CSS和JavaScript开发，无需服务器端支持，可轻松部署到任何静态网站托管平台。

## 项目文件结构

```
class_album/
├── index.html          # 主页面文件
├── README.md           # 项目说明文档
├── DEPLOYMENT.md       # 部署指南
├── videos/             # 视频文件目录
│   ├── sports.mp4
│   ├── spring.mp4
│   ├── graduation.mp4
│   ├── lab.mp4
│   ├── art.mp4
│   └── christmas.mp4
└── images/
    └── covers/         # 视频封面图片目录
        ├── sports.jpg
        ├── spring.jpg
        ├── graduation.jpg
        ├── lab.jpg
        ├── art.jpg
        └── christmas.jpg
```

## 部署选项

### 选项1：GitHub Pages（推荐）

#### 前提条件
- 一个GitHub账户（免费注册：https://github.com/join）

#### 部署步骤
1. 登录到您的GitHub账户
2. 点击右上角的 "+" 号，选择 "New repository"
3. 输入仓库名称（例如：class-album）
4. 选择设为 Public（公共）
5. 不要初始化 README、.gitignore 或 license
6. 点击 "Create repository"

7. 在本地计算机上，将项目文件打包并解压到新文件夹中
8. 打开终端或命令提示符，执行以下命令：
   ```bash
   cd path/to/your/class_album
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/您的用户名/您的仓库名.git
   git branch -M main
   git push -u origin main
   ```

9. 在GitHub仓库页面，点击 "Settings" 选项卡
10. 在左侧菜单中找到 "Pages"
11. 在 "Source" 部分，选择 "Deploy from a branch"
12. 选择分支 "main" 和文件夹 "/(root)"
13. 点击 "Save"

14. 几分钟后，您的网站将可以通过以下地址访问：
    ```
    https://您的用户名.github.io/您的仓库名/
    ```

### 选项2：Netlify（简单易用）

#### 前提条件
- 一个Netlify账户（免费注册：https://app.netlify.com/signup）

#### 部署步骤
1. 将项目文件打包成zip文件
2. 访问 https://app.netlify.com/
3. 登录到您的Netlify账户
4. 将zip文件拖拽到部署区域，或点击 "Choose a directory" 选择文件夹
5. 点击 "Deploy site"
6. 部署完成后，您将获得一个Netlify子域名

#### 自定义域名（可选）
1. 在Netlify仪表板中，进入您的网站设置
2. 点击 "Domain settings"
3. 添加自定义域名并按照说明操作

### 选项3：Vercel（现代化部署）

#### 前提条件
- 一个Vercel账户（免费注册：https://vercel.com/signup）

#### 部署步骤
1. 将项目文件打包成zip文件
2. 访问 https://vercel.com/
3. 登录到您的Vercel账户
4. 点击 "New Project"
5. 点击 "Import" 并选择您的项目文件夹或zip文件
6. 保持默认设置，点击 "Deploy"
7. 部署完成后，您将获得一个Vercel子域名

## 实际内容替换指南

由于演示目的，项目中的视频和图片文件目前为空文件。在实际使用中，请按以下方式替换：

### 视频文件
1. 将实际的视频文件放入 `videos` 目录
2. 确保视频格式为 MP4 (H.264)，以获得最佳兼容性
3. 推荐视频分辨率：
   - 横屏视频：1920x1080 (Full HD)
   - 竖屏视频：1080x1920

### 封面图片
1. 为每个视频创建一张封面图片，放入 `images/covers` 目录
2. 封面图片格式推荐为 JPG 或 PNG
3. 封面图片尺寸建议：
   - 横屏封面：800x450 像素
   - 竖屏封面：450x800 像素

### 文件命名
确保视频文件和封面图片的文件名与 `index.html` 中的引用一致：
```javascript
const videos = [
    { id: 1, title: "运动会精彩瞬间", cover: "images/covers/sports.jpg", src: "videos/sports.mp4" },
    { id: 2, title: "班级春游记录", cover: "images/covers/spring.jpg", src: "videos/spring.mp4" },
    { id: 3, title: "毕业典礼回顾", cover: "images/covers/graduation.jpg", src: "videos/graduation.mp4" },
    { id: 4, title: "实验室探索", cover: "images/covers/lab.jpg", src: "videos/lab.mp4" },
    { id: 5, title: "艺术节表演", cover: "images/covers/art.jpg", src: "videos/art.mp4" },
    { id: 6, title: "圣诞联欢会", cover: "images/covers/christmas.jpg", src: "videos/christmas.mp4" }
];
```

## 微信浏览器兼容性

网站已针对微信浏览器进行了优化，通过以下方式确保正常播放：

1. 使用用户手势触发视频播放
2. 通过 `WeixinJSBridgeReady` 事件处理微信浏览器的特殊性

## 文件大小限制

不同平台对文件大小有不同的限制：

- GitHub Pages：单个文件最大100MB，仓库总大小建议不超过1GB
- Netlify：单个文件最大50MB（免费账户）
- Vercel：单个文件最大50MB（免费账户）

对于大视频文件，建议：
1. 压缩视频以减小文件大小
2. 使用云存储服务（如阿里云OSS、腾讯云COS）存储视频文件
3. 修改 `index.html` 中的视频链接指向云存储URL

## 故障排除

### 网站无法访问
1. 检查所有文件是否已正确上传到仓库
2. 确认部署平台的设置是否正确
3. 检查文件路径是否正确

### 视频无法播放
1. 检查视频文件是否存在且路径正确
2. 确认视频格式为 MP4 (H.264)
3. 检查文件大小是否超出平台限制

### 微信中无法播放
1. 确保网站通过 HTTPS 访问
2. 检查是否正确处理了微信浏览器的兼容性问题
3. 确认视频文件格式和编码正确

## 技术支持

如需进一步帮助，请参考以下资源：
- GitHub Pages 文档：https://docs.github.com/en/pages
- Netlify 文档：https://docs.netlify.com/
- Vercel 文档：https://vercel.com/docs

## 联系方式

如有任何问题，请通过以下方式联系：
- 提交 GitHub Issues（如果使用GitHub Pages）
- 平台内置支持系统（Netlify/Vercel）
