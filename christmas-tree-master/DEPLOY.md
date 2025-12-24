# 🚀 部署指南

本指南将帮助你将这个 3D 圣诞树项目部署到网页上，让你的朋友可以通过链接访问并交互。

## 📋 部署前准备

### 1. 确保文件完整
- ✅ `public/music/background.m4a` - 背景音乐文件
- ✅ `public/photos/` - 照片文件夹（包含 top.jpg 和 1-31.jpg）
- ✅ 所有源代码文件

### 2. 测试本地构建
```bash
# 安装依赖（如果还没安装）
npm install

# 构建项目
npm run build

# 预览构建结果
npm run preview
```

如果预览正常，说明可以部署了！

---

## 🌟 推荐方案：Vercel（最简单）

### 优点
- ✅ 完全免费
- ✅ 自动 HTTPS
- ✅ 全球 CDN 加速
- ✅ 自动部署（连接 GitHub 后）
- ✅ 支持自定义域名

### 步骤

#### 方式 A：通过网页部署（推荐新手）

1. **准备 GitHub 仓库**
   - 在 GitHub 创建新仓库
   - 将项目代码推送到仓库

2. **部署到 Vercel**
   - 访问 [vercel.com](https://vercel.com)
   - 用 GitHub 账号登录
   - 点击 "Add New..." → "Project"
   - 选择你的仓库
   - 点击 "Import"
   - Vercel 会自动检测 Vite 项目
   - 点击 "Deploy" 等待完成

3. **完成！**
   - 部署完成后会得到一个链接，例如：`https://your-project.vercel.app`
   - 分享这个链接给朋友即可

#### 方式 B：通过命令行部署

```bash
# 安装 Vercel CLI
npm install -g vercel

# 登录 Vercel
vercel login

# 在项目目录下部署
vercel

# 生产环境部署
vercel --prod
```

---

## 🌐 方案二：Netlify

### 步骤

1. **构建项目**
   ```bash
   npm run build
   ```

2. **网页部署**
   - 访问 [netlify.com](https://www.netlify.com)
   - 用 GitHub 账号登录
   - 拖拽 `dist` 文件夹到页面
   - 或连接 GitHub 仓库自动部署

3. **完成！**
   - 获得链接，例如：`https://your-project.netlify.app`

---

## 📦 方案三：GitHub Pages

### 步骤

1. **安装 gh-pages**
   ```bash
   npm install --save-dev gh-pages
   ```

2. **修改 vite.config.ts**
   ```typescript
   import { defineConfig } from 'vite'
   import react from '@vitejs/plugin-react'

   export default defineConfig({
     plugins: [react()],
     base: '/your-repo-name/' // 替换为你的 GitHub 仓库名
   })
   ```

3. **添加部署脚本到 package.json**
   ```json
   {
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

4. **部署**
   ```bash
   npm run deploy
   ```

5. **启用 GitHub Pages**
   - 在 GitHub 仓库设置中
   - 找到 "Pages" 选项
   - 选择 `gh-pages` 分支
   - 保存

6. **访问**
   - 链接格式：`https://your-username.github.io/your-repo-name/`

---

## 🔧 其他部署选项

### Cloudflare Pages
1. 访问 [pages.cloudflare.com](https://pages.cloudflare.com)
2. 连接 GitHub 仓库
3. 构建命令：`npm run build`
4. 输出目录：`dist`

### Firebase Hosting
```bash
# 安装 Firebase CLI
npm install -g firebase-tools

# 登录
firebase login

# 初始化
firebase init hosting

# 部署
firebase deploy
```

### 传统服务器
1. 运行 `npm run build`
2. 将 `dist` 文件夹内容上传到服务器
3. 配置 Web 服务器（Nginx/Apache）指向 `dist` 目录

---

## ⚠️ 重要注意事项

### 1. HTTPS 要求
- **手势识别功能需要 HTTPS** 才能使用摄像头
- Vercel、Netlify 等平台自动提供 HTTPS
- 如果使用自己的服务器，必须配置 SSL 证书

### 2. 文件大小优化
- 压缩照片文件（建议每张 < 500KB）
- 压缩音乐文件（建议 < 5MB）
- 使用工具如 [TinyPNG](https://tinypng.com) 压缩图片

### 3. 浏览器兼容性
- Chrome/Edge（推荐）
- Firefox
- Safari
- 移动端浏览器（部分功能可能受限）

### 4. 性能优化
- 首次加载可能需要一些时间（加载 3D 资源和 AI 模型）
- 建议在部署前测试不同网络环境

---

## 🐛 常见问题

### Q: 部署后音乐无法播放？
A: 检查 `public/music/background.m4a` 文件是否存在，路径是否正确。

### Q: 照片不显示？
A: 确保 `public/photos/` 目录下的照片文件名正确（top.jpg, 1.jpg, 2.jpg...）

### Q: 手势识别不工作？
A: 确保网站使用 HTTPS，并且用户允许了摄像头权限。

### Q: 构建失败？
A: 检查 Node.js 版本（建议 v18+），确保所有依赖已安装。

---

## 📞 需要帮助？

如果遇到问题，可以：
1. 检查浏览器控制台的错误信息
2. 查看部署平台的日志
3. 在本地运行 `npm run preview` 测试构建结果

---

祝部署顺利！🎄✨

