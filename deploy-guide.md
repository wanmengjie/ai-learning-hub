# 🚀 AI学习资源中心 - 一键部署指南

## 方案一：GitHub Pages (推荐 - 完全免费)

### 步骤1: 创建GitHub仓库
1. 访问 [github.com](https://github.com) 并登录
2. 点击右上角 "+" -> "New repository"
3. 仓库名填写：`ai-learning-hub`
4. 选择 "Public"
5. 勾选 "Add a README file"
6. 点击 "Create repository"

### 步骤2: 上传文件
1. 在仓库页面点击 "uploading an existing file"
2. 将 `index.html` 文件拖拽到上传区域
3. 在底部提交信息填写："Add AI learning hub"
4. 点击 "Commit changes"

### 步骤3: 启用GitHub Pages
1. 在仓库页面点击 "Settings" 标签页
2. 在左侧菜单找到 "Pages"
3. 在 "Source" 下拉菜单选择 "Deploy from a branch"
4. "Branch" 选择 "main"
5. 点击 "Save"

### 步骤4: 获取网站地址
- 几分钟后，你的网站地址就是：
- `https://你的GitHub用户名.github.io/ai-learning-hub`

---

## 方案二：Netlify (拖拽部署)

### 一键部署：
1. 访问 [netlify.com](https://netlify.com)
2. 点击 "Sign up" 注册账号
3. 注册完成后，直接将整个 `ai-learning-hub` 文件夹拖拽到页面中
4. 几秒钟后自动部署完成，获得一个类似 `https://xxx.netlify.app` 的域名

---

## 方案三：Vercel (高性能)

### 快速部署：
1. 访问 [vercel.com](https://vercel.com)
2. 用GitHub账号登录
3. 点击 "New Project"
4. 导入你的GitHub仓库 `ai-learning-hub`
5. 点击 "Deploy"
6. 几分钟后获得域名

---

## 🎯 推荐选择

| 平台 | 优势 | 适合人群 |
|------|------|----------|
| **GitHub Pages** | 完全免费、稳定、可绑定域名 | 有GitHub账号的用户 |
| **Netlify** | 部署最简单、功能丰富 | 追求简单的用户 |
| **Vercel** | 性能最佳、全球加速 | 对性能有要求的用户 |

## ✅ 部署成功后

1. **测试功能** - 确保所有链接和功能正常
2. **设为首页** - 将网址设为浏览器首页
3. **分享给朋友** - 让更多人受益
4. **定期更新** - 添加新的学习资源

## 🛠️ 高级配置

### 绑定自定义域名 (GitHub Pages)
1. 购买域名（如：ai-learning.com）
2. 在仓库根目录创建 `CNAME` 文件
3. 文件内容写入你的域名
4. 在域名服务商设置CNAME记录指向 `你的用户名.github.io`

### HTTPS证书
- 所有平台都自动提供免费HTTPS证书

---

**🎉 恭喜！现在全世界的AI学习者都可以访问你的学习资源中心了！** 