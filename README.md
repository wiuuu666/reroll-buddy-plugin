# reroll-buddy

刷出理想的 Claude Code buddy - 支持搜索闪光传说级卡皮巴拉等稀有物种。

## 功能

- 搜索指定物种、稀有度、帽子的 buddy
- 支持闪光 (shiny) 条件
- 支持属性值筛选
- 自动更新 Claude Code 配置

## 安装

### 方法 1: 直接复制到本地插件目录

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/reroll-buddy-plugin.git

# 复制到 Claude Code 插件目录
cp -r reroll-buddy-plugin ~/.claude/plugins/local/reroll-buddy
```

### 方法 2: 使用 commands 目录

如果你只需要 `/reroll-buddy` 命令：

```bash
# 复制命令和脚本
cp reroll-buddy-plugin/reroll-buddy.md ~/.claude/commands/
cp reroll-buddy-plugin/buddy-reroll.js ~/.claude/commands/
```

## 使用方法

### 通过 /skills 触发

输入 `/skills`，选择 `reroll-buddy`。

### 直接对话触发

说 "帮我刷一个闪光传说级卡皮巴拉" 即可自动触发。

### 带参数调用

```
/reroll-buddy --species capybara --rarity legendary --shiny
/reroll-buddy --species dragon --rarity legendary --hat crown
/reroll-buddy --rarity epic --shiny --count 5
```

## 可用选项

| 选项 | 说明 | 可选值 |
|------|------|--------|
| `--species` | 物种 | duck, goose, blob, cat, dragon, octopus, owl, penguin, turtle, snail, ghost, axolotl, **capybara**, cactus, robot, rabbit, mushroom, chonk |
| `--rarity` | 稀有度 | common, uncommon, rare, epic, **legendary** |
| `--shiny` | 闪光 | 无参数，启用即可 |
| `--hat` | 帽子 | none, crown, tophat, propeller, halo, wizard, beanie, tinyduck |
| `--eye` | 眼睛 | ·, ✦, ×, ◉, @, ° |
| `--min-stats` | 最低属性 | 数字，默认 90 |
| `--count` | 结果数量 | 数字，默认 3 |
| `--max` | 最大迭代 | 数字，默认 50000000 |

## 重要说明

**必须使用 Node.js 运行搜索脚本！**

- `node buddy-reroll.js` → FNV-1a 哈希（正确 ✓）
- `bun buddy-reroll.js` → Bun.hash（不匹配 ✗）

Claude Code 使用 FNV-1a 哈希算法，Bun.hash 的结果与实际不同。

## 工作原理

1. Buddy 由 `userID + SALT` 的哈希值决定
2. SALT 值为 `friend-2026-401`
3. 通过随机生成 userID 并验证哈希结果来搜索目标 buddy
4. 找到合适的 userID 后更新 `~/.claude.json`
5. 删除 `companion` 缓存字段以显示新 buddy
6. 重启 Claude Code 生效

## 文件结构

```
reroll-buddy/
├── .claude-plugin/
│   └── plugin.json          # 插件元数据
├── skills/
│   └── reroll-buddy/
│       └── SKILL.md         # Skill 定义
├── buddy-reroll.js          # 搜索脚本
├── README.md                # 说明文档
└── LICENSE                  # MIT 许可证
```

## 许可证

MIT License