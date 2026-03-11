# Telegram Bot Setup Skill

**技能位置**: `~/.openclaw/shared/skills/telegram-bot-setup/`

---

## 📋 技能内容

| 文件 | 用途 |
|------|------|
| `SKILL.md` | 完整配置指南（问答式） |

---

## 🎯 支持的场景

1. **单 Bot 单 Agent** — 一个 Bot 对应一个 Agent
2. **多 Bot 多 Agent** — 多个 Bot 对应多个 Agent
3. **群组消息** — 支持群组和 Topics

---

## 🚀 使用方法

**其他 Agent 可以**:

1. **读取技能**:
   ```bash
   cat ~/.openclaw/shared/skills/telegram-bot-setup/SKILL.md
   ```

2. **按场景跳转**:
   - 场景 A: 单 Bot 单 Agent
   - 场景 B: 多 Bot 多 Agent
   - 场景 C: 群组消息支持

3. **使用问答流程**:
   - 按 SKILL.md 中的问答式流程指导用户
   - 复制配置示例
   - 使用排查清单

---

## 📋 快速开始

**指导用户**:

1. **获取 Bot Token**
   - Telegram 联系 `@BotFather`
   - `/newbot` 创建 Bot
   - 复制 Token

2. **获取 Group ID**（如需要）
   - 群组中添加 `@MissRose_bot`
   - 发送 `/id` 获取 ID

3. **按场景配置**
   - 参考 SKILL.md 对应场景
   - 复制配置示例
   - 重启 Gateway

---

## ✅ 测试清单

指导用户完成后确认：
- [ ] Bot Token 已配置
- [ ] openclaw.json 已更新
- [ ] Gateway 已重启
- [ ] 个人消息测试通过
- [ ] 群组消息测试通过（如配置）

---

**技能已就绪，可供其他 Agent 学习调用！**
