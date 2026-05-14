# 李一鸣个人简历网站

一个现代、简洁、高端的个人简历与作品集网站，基于 React + Vite 构建，适合部署到 Vercel。

## 功能特性

- 响应式单页简历网站
- 平滑滚动导航与当前 section 高亮
- 浅色 / 深色主题切换，并通过 localStorage 记忆偏好
- 项目卡片悬浮动画与详情弹窗
- 技能进度条动画展示
- 联系表单客户端校验与反馈提示
- Vercel 一键部署配置

## 本地预览

```bash
npm install
npm run dev
```

启动后在浏览器打开终端提示的本地地址，通常是：

```bash
http://localhost:5173
```

## 构建生产版本

```bash
npm run build
npm run preview
```

## 部署到 Vercel

1. 将项目上传到 GitHub / GitLab / Bitbucket。
2. 在 Vercel 中导入该仓库。
3. Vercel 会自动识别 Vite 项目，也可使用本项目自带的 `vercel.json`：
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. 点击 Deploy 即可上线。

## 项目结构

```text
.
├── index.html
├── package.json
├── vercel.json
├── src
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
└── README.md
```

## 自定义建议

- 将 `src/App.jsx` 中的 GitHub、LinkedIn、邮箱替换为真实链接。
- 将头像占位图 `https://via.placeholder.com/150` 替换为个人照片。
- 如果需要真实发送邮件，可接入 Formspree、EmailJS 或 Vercel Serverless Functions。
