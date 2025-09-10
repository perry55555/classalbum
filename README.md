# 班级相册网站

这是一个为班级制作的相册网站，支持在移动设备上观看本地视频。

## 部署到 GitHub Pages

此版本已针对您的GitHub账户(perry55555)和仓库(album)进行了优化。

### 部署步骤

1. 确保您已安装并登录GitHub CLI:
   ```bash
   gh auth login
   ```

2. 运行优化的部署脚本:
   ```bash
   chmod +x deploy.sh
   ./deploy.sh
   ```

3. 脚本将自动完成以下操作:
   - 检查仓库是否存在，如不存在则创建
   - 初始化git仓库并提交文件
   - 推送代码到GitHub
   - 启用GitHub Pages

4. 部署完成后，您的网站将在几分钟内可以通过以下链接访问:
   https://perry55555.github.io/album

### 目录结构

- `index.html` - 网站主页
- `videos/` - 存放视频文件的目录
- `images/covers/` - 存放视频封面图片的目录

### 自定义内容

1. 替换 `videos/` 目录中的视频文件
2. 替换 `images/covers/` 目录中的封面图片
3. 根据需要修改 `index.html` 中的视频信息

### 注意事项

- 视频文件大小限制为100MB（GitHub限制）
- 建议使用MP4格式以获得最佳兼容性
- 如需更新内容，只需重新推送更改到仓库
