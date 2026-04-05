---
name: reroll-buddy
description: Use this skill when the user wants to reroll or change their Claude Code buddy/companion, wants a shiny legendary species (capybara, dragon, cat, etc.), asks about buddy stats or attributes, or mentions "刷buddy"、"闪光传说"、"卡皮巴拉"等关键词.
version: 1.0.0
---

# /reroll-buddy — 刷出一个理想的 Claude Code Buddy

帮助用户刷出一个理想的 buddy（同伴），包括闪光传说级卡皮巴拉等稀有物种。

---

## 重要前提

**必须使用 Node.js (FNV-1a 哈希算法)**，不能用 Bun！

- `bun buddy-reroll.js` → 使用 Bun.hash（结果与 Claude Code 不匹配）
- `node buddy-reroll.js` → 使用 FNV-1a（正确！）

SALT 值已验证为 `friend-2026-401`。

---

## 可用选项

### 物种 (--species)
`duck`, `goose`, `blob`, `cat`, `dragon`, `octopus`, `owl`, `penguin`, `turtle`, `snail`, `ghost`, `axolotl`, `capybara`, `cactus`, `robot`, `rabbit`, `mushroom`, `chonk`

### 稀有度 (--rarity)
`common`, `uncommon`, `rare`, `epic`, `legendary`

### 眼睛 (--eye)
`·`, `✦`, `×`, `◉`, `@`, `°`

### 帽子 (--hat)
`none`, `crown`, `tophat`, `propeller`, `halo`, `wizard`, `beanie`, `tinyduck`

### 其他选项
- `--shiny` — 要求闪光
- `--min-stats [value]` — 要求所有属性 >= 值（默认 90）
- `--count <n>` — 找多少个结果（默认 3）
- `--max <n>` — 最大迭代次数（默认 50000000）

---

## 执行步骤

### 1. 确认 buddy-reroll.js 位置

脚本位置：
- `~/.claude/commands/buddy-reroll.js`
- `E:/Claude Code/buddy/buddy-reroll.js`

如果不存在，提示用户需要先获取脚本。

### 2. 解析用户参数

根据用户输入解析想要的条件。如果参数不足，询问用户：

1. **物种偏好**："你想要什么物种？（capybara, dragon, cat, duck 等）"
2. **稀有度**："最低稀有度？（legendary, epic, rare 等）"
3. **是否闪光**："是否要求闪光？"
4. **帽子偏好**："有想要的帽子吗？（crown, halo, wizard, tinyduck 等）"
5. **数量**："要找几个候选？（默认 10）"

### 3. 执行搜索（关键！）

**必须用 Node.js 运行：**

```bash
node ~/.claude/commands/buddy-reroll.js --species capybara --rarity legendary --shiny --count 10 --max 100000000
```

**不要用 bun！** Bun.hash 结果不匹配。

### 4. 展示结果

列出找到的 buddy，格式化展示：
- 物种、稀有度、眼睛、帽子、是否闪光
- 属性值（DEBUGGING, PATIENCE, CHAOS, WISDOM, SNARK）
- userID（用于更新配置）

推荐高属性或有特别帽子的选项。

### 5. 用户选择

让用户选择喜欢的 buddy（输入编号）。

### 6. 更新配置文件

更新 `~/.claude.json`：

1. 读取当前配置
2. 替换 `userID` 为选定的新值
3. **删除 `companion` 字段**（缓存会阻止新 buddy 显示）
4. 写入更新后的配置

### 7. 验证更新

用 `--check` 验证新 userID：
```bash
node ~/.claude/commands/buddy-reroll.js --check <新userID>
```

确认显示正确的物种、稀有度等。

### 8. 提示重启

告诉用户：
- 重启 Claude Code（完全退出后重新启动）
- 新 buddy 会根据 userID 自动生成并缓存

---

## 常见问题

### Q: 为什么显示的还是旧 buddy？

A: 配置文件中有 `companion` 字段缓存了旧数据，必须删除该字段。

### Q: 为什么 Bun 搜索的结果不生效？

A: Claude Code 使用 FNV-1a 哈希，Bun 使用 Bun.hash，两者结果不同。必须用 Node.js。

### Q: 属性值是怎么生成的？

A: 属性由 userID + SALT 的哈希值决定，无法自定义具体数值，只能通过搜索找到合适的组合。

---

## 示例用法

```bash
# 找闪光传说级卡皮巴拉
/reroll-buddy --species capybara --rarity legendary --shiny

# 找戴皇冠的传说级龙
/reroll-buddy --species dragon --rarity legendary --hat crown

# 找属性全 90+ 的传说级
/reroll-buddy --rarity legendary --min-stats 90

# 只找 5 个结果
/reroll-buddy --species cat --rarity epic --shiny --count 5
```

---

## 执行检查清单

1. ✅ 确认使用 **Node.js**（不是 Bun）
2. ✅ 搜索时指定足够大的 `--max`（如 100000000）
3. ✅ 用户选择后更新 userID
4. ✅ 删除 companion 缓存字段
5. ✅ 验证新 userID 正确
6. ✅ 提示用户重启 Claude Code