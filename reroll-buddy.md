---
description: Reroll Claude Code buddy to get a shiny legendary companion of your choice
argument-hint: [--species <name>] [--rarity <name>] [--shiny] [--hat <name>] [--count <n>]
---

# /reroll-buddy — 刷出一个理想的 Claude Code Buddy

帮助用户刷出一个理想的 buddy（同伴），包括闪光传说级卡皮巴拉等稀有物种。

Arguments passed: `$ARGUMENTS`

---

## 重要前提

**必须使用 Node.js (FNV-1a 哈希算法)**，不能用 Bun！

SALT 值已验证为 `friend-2026-401`。

---

## 执行步骤

### 1. 确认 buddy-reroll.js 位置

脚本位置：
- `~/.claude/commands/buddy-reroll.js`
- 当前项目目录

如果不存在，提示用户需要先获取脚本。

### 2. 解析用户参数

询问偏好：物种、稀有度、闪光、帽子、数量。

### 3. 执行搜索

```bash
node ~/.claude/commands/buddy-reroll.js --species capybara --rarity legendary --shiny --count 10 --max 100000000
```

### 4. 展示结果并让用户选择

### 5. 更新 ~/.claude.json

- 替换 userID
- 删除 companion 缓存字段

### 6. 验证并提示重启