# 📤 技能发布指南

**技能**: telegram-bot-setup  
**版本**: 1.0.0  
**准备时间**: 2026-03-11

---

## ✅ 文件结构已准备

```
telegram-bot-setup/
├── SKILL.md          ✅ 技能主文档
├── README.md         ✅ 快速参考
├── _meta.json        ✅ ClawHub 元数据（待填写用户 ID）
├── package.json      ✅ Node.js 包信息
├── .gitignore        ✅ Git 忽略规则
├── LICENSE           ✅ MIT 许可证
└── PUBLISH_GUIDE.md  ✅ 本文件
```

---

## 🎯 你需要完成的步骤

### Step 1: 注册 ClawHub 账号

**访问**: https://clawhub.ai

1. 打开网站
2. 点击 "Sign Up" 或 "Register"
3. 填写注册信息
4. 验证邮箱
5. **记录你的用户 ID**（在个人设置中查看）

**用户 ID 格式示例**: `kn7dysjcrg739jqwtz8k12xapd80yswr`

---

### Step 2: 创建 GitHub 仓库

**访问**: https://github.com/new

1. **仓库名称**: `openclaw-skills`
2. **可见性**: Public（公开）
3. **初始化**: 
   - ✅ Add a README file
   - ❌ 不需要 .gitignore（我们已准备）
   - ❌ 不需要 license（我们已有 MIT）
4. 点击 "Create repository"

**记录仓库 URL**: `https://github.com/你的用户名/openclaw-skills`

---

### Step 3: 更新 _meta.json

**编辑文件**: `_meta.json`

**将以下内容**：
```json
{
  "ownerId": "YOUR_CLAWHUB_USER_ID",
  ...
}
```

**替换为**：
```json
{
  "ownerId": "你的 ClawHub 用户 ID",
  ...
}
```

---

### Step 4: 更新 package.json

**编辑文件**: `package.json`

**将以下内容**：
```json
"repository": {
  "url": "https://github.com/stupidearbre/openclaw-skills"
}
```

**替换为你的 GitHub 仓库 URL**：
```json
"repository": {
  "url": "https://github.com/你的用户名/openclaw-skills"
}
```

---

### Step 5: 推送到 GitHub

**在终端执行**：

```bash
# 进入技能目录
cd /home/node/.openclaw/shared/skills/telegram-bot-setup/

# 初始化 Git（如果还没有）
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: telegram-bot-setup skill v1.0.0"

# 添加远程仓库（替换为你的仓库 URL）
git remote add origin https://github.com/你的用户名/openclaw-skills.git

# 推送
git push -u origin main
```

---

### Step 6: 发布到 ClawHub

**安装 ClawHub CLI**（如果需要）：
```bash
npm install -g @clawhub/cli
```

**登录 ClawHub**：
```bash
clawhub login
```

**发布技能**：
```bash
cd /home/node/.openclaw/shared/skills/telegram-bot-setup/
clawhub publish .
```

**验证发布**：
```bash
clawhub search telegram-bot-setup
```

---

## 📋 检查清单

完成发布前确认：

- [ ] ClawHub 账号已注册
- [ ] 用户 ID 已记录
- [ ] GitHub 仓库已创建
- [ ] _meta.json 已更新用户 ID
- [ ] package.json 已更新仓库 URL
- [ ] 代码已推送到 GitHub
- [ ] ClawHub CLI 已安装
- [ ] 技能已发布到 ClawHub
- [ ] 发布验证通过

---

## 🆘 需要帮助？

**常见问题**：

### Q: 找不到用户 ID？
A: 登录 ClawHub 后，在个人设置（Settings）中查看

### Q: GitHub 推送失败？
A: 确认仓库 URL 正确，且有访问权限

### Q: ClawHub CLI 安装失败？
A: 确认 Node.js 已安装：`node -v`

---

## 📞 完成后

发布完成后，告诉我：
> "技能已发布到 ClawHub"

我会更新技能索引和文档。

---

**准备就绪，等待你的操作！** 🚀
