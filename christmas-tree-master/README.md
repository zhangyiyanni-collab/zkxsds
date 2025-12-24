# 🎄 Grand Luxury Interactive 3D Christmas Tree

> 一个基于 **React**, **Three.js (R3F)** 和 **AI 手势识别** 的高保真 3D 圣诞树 Web 应用。

这个项目不仅仅是一棵树，它是一个承载记忆的交互式画廊。成百上千个粒子、璀璨的彩灯和悬浮的拍立得照片共同组成了一棵奢华的圣诞树。用户可以通过手势控制树的形态（聚合/散开）和视角旋转，体验电影级的视觉盛宴。

![Project Preview](public/preview.png)
*(注：建议在此处上传一张你的项目运行截图)*

## ✨ 核心特性

* **极致视觉体验**：由 45,000+ 个发光粒子组成的树身，配合动态光晕 (Bloom) 和辉光效果，营造梦幻氛围。
* **记忆画廊**：照片以“拍立得”风格悬浮在树上，每一张都是一个独立的发光体，支持双面渲染。
* **AI 手势控制**：无需鼠标，通过摄像头捕捉手势即可控制树的形态（聚合/散开）和视角旋转。
* **丰富细节**：包含动态闪烁的彩灯、飘落的金银雪花、以及随机分布的圣诞礼物和糖果装饰。
* **高度可定制**：**支持用户轻松替换为自己的照片，并自由调整照片数量。**

## 🛠️ 技术栈

* **框架**: React 18, Vite
* **3D 引擎**: React Three Fiber (Three.js)
* **工具库**: @react-three/drei, Maath
* **后期处理**: @react-three/postprocessing
* **AI 视觉**: MediaPipe Tasks Vision (Google)

## 🚀 快速开始

### 1. 环境准备
确保你的电脑已安装 [Node.js](https://nodejs.org/) (建议 v18 或更高版本)。

### 2. 安装依赖
在项目根目录下打开终端，运行：```bash npm install
### 3. 启动项目
npm run dev
### 🖼️ 自定义照片
### 1. 准备照片
找到项目目录下的 public/photos/ 文件夹。

顶端大图/封面图：命名为 top.jpg（将显示在树顶的立体五角星上）。

树身照片：命名为 1.jpg, 2.jpg, 3.jpg ... 依次类推。

建议：使用正方形或 4:3 比例的图片，文件大小不宜过大（建议单张 500kb 以内以保证流畅度）
### 2. 替换照片
直接将你自己的照片复制到 public/photos/ 文件夹中，覆盖原有的图片即可。请保持文件名格式不变（1.jpg, 2.jpg 等）。
### 3. 修改照片数量 (增加或减少)
如果你放入了更多照片（例如从默认的 31 张增加到 100 张），需要修改代码以通知程序加载它们。
打开文件：src/App.tsx
找到大约 第 19 行 的代码：// --- 动态生成照片列表 (top.jpg + 1.jpg 到 31.jpg) ---
const TOTAL_NUMBERED_PHOTOS = 31; // <--- 修改这个数字！
### 🖐️ 手势控制说明
* **本项目内置了 AI 手势识别系统，请站在摄像头前进行操作（屏幕右下角有 DEBUG 按钮可查看摄像头画面）**：
🖐 张开手掌 (Open Palm)	Disperse (散开)	圣诞树炸裂成漫天飞舞的粒子和照片
✊ 握紧拳头 (Closed Fist)	Assemble (聚合)	所有元素瞬间聚合成一棵完美的圣诞树
👋 手掌左右移动	旋转视角	手向左移，树向左转；手向右移，树向右转
👋 手掌上下移动	俯仰视角	手向上移，视角抬高；手向下移，视角降低
### ⚙️ 进阶配置
* **如果你熟悉代码，可以在 src/App.tsx 中的 CONFIG 对象里调整更多视觉参数**：
  const CONFIG = {
  colors: { ... }, // 修改树、灯光、边框的颜色
  counts: {
    foliage: 15000,   // 修改树叶粒子数量 (配置低可能会卡)
    ornaments: 300,   // 修改悬挂的照片/拍立得数量
    lights: 400       // 修改彩灯数量
  },
  tree: { height: 22, radius: 9 }, // 修改树的大小
  // ...
};
## 🌐 部署到网页

### 方法一：Vercel 部署（推荐，最简单）

1. **安装 Vercel CLI**（如果还没有）：
   ```bash
   npm install -g vercel
   ```

2. **构建项目**：
   ```bash
   npm run build
   ```

3. **部署**：
   ```bash
   vercel
   ```
   按照提示操作，Vercel 会自动检测项目类型并部署。

4. **或者使用网页版**：
   - 访问 [vercel.com](https://vercel.com)
   - 用 GitHub 账号登录
   - 点击 "New Project"
   - 导入你的 GitHub 仓库
   - Vercel 会自动构建和部署

### 方法二：Netlify 部署

1. **构建项目**：
   ```bash
   npm run build
   ```

2. **安装 Netlify CLI**：
   ```bash
   npm install -g netlify-cli
   ```

3. **部署**：
   ```bash
   netlify deploy --prod --dir=dist
   ```

4. **或者使用网页版**：
   - 访问 [netlify.com](https://www.netlify.com)
   - 用 GitHub 账号登录
   - 拖拽 `dist` 文件夹到 Netlify 页面即可

### 方法三：GitHub Pages 部署

1. **安装 gh-pages**：
   ```bash
   npm install --save-dev gh-pages
   ```

2. **在 package.json 中添加脚本**：
   ```json
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```

3. **修改 vite.config.ts**，添加 base 路径（如果使用 GitHub Pages）：
   ```typescript
   export default defineConfig({
     plugins: [react()],
     base: '/your-repo-name/' // 替换为你的仓库名
   })
   ```

4. **部署**：
   ```bash
   npm run deploy
   ```

### 方法四：其他静态托管服务

项目构建后会生成 `dist` 文件夹，你可以将整个 `dist` 文件夹的内容上传到任何静态网站托管服务，例如：
- **Cloudflare Pages**
- **Firebase Hosting**
- **AWS S3 + CloudFront**
- **阿里云 OSS**
- **腾讯云 COS**

### 📝 部署前检查清单

- ✅ 确保 `public/music/background.m4a` 文件存在
- ✅ 确保 `public/photos/` 目录下有照片文件
- ✅ 运行 `npm run build` 确保构建成功
- ✅ 测试 `npm run preview` 预览构建结果

### 🔒 重要提示

- **HTTPS 要求**：手势识别功能需要 HTTPS 环境才能使用摄像头
- **文件大小**：确保照片和音乐文件不要太大，建议压缩后上传
- **浏览器兼容性**：现代浏览器（Chrome、Firefox、Safari、Edge）都支持

### 📄 License
MIT License. Feel free to use and modify for your own holiday celebrations!
### Merry Christmas! 🎄✨

