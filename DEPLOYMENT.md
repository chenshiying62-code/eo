# Easy Offer 部署指南

## 🚀 快速部署方案

### 方案 1：Vercel（推荐 ⭐⭐⭐⭐⭐）

**为什么选择 Vercel？**
- ✅ 完全免费（个人使用无限制）
- ✅ 自动 HTTPS（无需配置）
- ✅ 全球 CDN 加速
- ✅ 每次推送代码自动部署
- ✅ 专为 Next.js 优化，零配置

**部署步骤（5 分钟完成）：**

1. **注册 Vercel 账号**
   - 访问：https://vercel.com
   - 点击 "Sign Up"
   - 使用 GitHub、GitLab 或 Bitbucket 账号登录

2. **创建项目**
   - 登录后，点击 "Add New" → "Project"
   - 选择 "Import Git Repository"
   - 如果项目在 GitHub 上，直接导入
   - 如果不在，可以使用 Vercel CLI

3. **部署项目**

   **方式 A：通过 GitHub（推荐）**
   ```
   # 在项目文件夹初始化 Git
   cd c:/Users/linyisychen/CodeBuddy/20260313110751
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   
   # 在 GitHub 创建新仓库后执行
   git remote add origin https://github.com/你的用户名/easy-offer.git
   git push -u origin main
   ```

   **方式 B：使用 Vercel CLI**
   ```bash
   # 安装 Vercel CLI
   npm install -g vercel

   # 登录
   vercel login

   # 部署
   cd c:/Users/linyisychen/CodeBuddy/20260313110751
   vercel
   ```

4. **完成**
   - Vercel 会自动检测 Next.js 配置
   - 点击 "Deploy" 按钮
   - 等待 1-2 分钟
   - 获得一个类似 `https://easy-offer.vercel.app` 的域名

---

### 方案 2：Netlify（备选）

1. 访问 https://netlify.com
2. 注册/登录
3. 点击 "Add new site" → "Deploy manually"
4. 将 `.next` 文件夹拖拽上传
5. 或连接 Git 仓库自动部署

---

### 方案 3：腾讯云 CloudBase（国内）

1. 在 IDE 右侧菜单点击 "CloudBase"
2. 完成授权
3. 创建项目
4. 部署

---

### 方案 4：导出静态文件部署

**适合：有自有服务器的用户**

1. **导出静态文件**
   ```bash
   cd c:/Users/linyisychen/CodeBuddy/20260313110751
   npm run build
   ```

2. **部署到服务器**
   - 将 `.next` 文件夹上传到服务器
   - 或使用 PM2 运行 Node.js 应用

3. **启动生产服务器**
   ```bash
   npm start
   ```

---

## 📝 部署前检查清单

- [x] 项目已成功构建（`npm run build` 通过）
- [x] TypeScript 类型检查通过
- [x] 无运行时错误
- [x] 已配置环境变量（如需要）
- [x] 已准备 vercel.json 配置文件

---

## 🔧 环境变量（可选）

如果未来需要集成 AI 服务，可以在 Vercel 设置中添加：

```
OPENAI_API_KEY=你的API密钥
ANTHROPIC_API_KEY=你的API密钥
```

---

## 🌐 域名绑定（可选）

部署成功后，您可以绑定自己的域名：

1. 在 Vercel 项目设置中
2. 点击 "Domains"
3. 添加您的域名
4. 按照提示配置 DNS

---

## 📊 监控和分析

Vercel 提供：
- 访问统计
- 性能分析
- 错误日志
- 构建日志

访问：项目 → Analytics

---

## 🔄 自动部署

配置 Git + Vercel 后：
1. 本地修改代码
2. `git commit` 和 `git push`
3. Vercel 自动检测到更新
4. 自动重新构建和部署
5. 无需手动操作

---

## ❓ 常见问题

**Q: 部署需要多长时间？**
A: 首次部署约 2-3 分钟，后续更新约 1 分钟。

**Q: 有流量限制吗？**
A: Vercel 免费版：100GB 带宽/月，足够个人使用。

**Q: 可以自定义域名吗？**
A: 可以，在 Vercel 中添加域名并配置 DNS 即可。

**Q: 如何更新网站？**
A: git push 代码后自动更新，或手动点击 "Redeploy"。

---

## 📞 需要帮助？

- Vercel 文档：https://vercel.com/docs
- Next.js 部署：https://nextjs.org/docs/deployment
