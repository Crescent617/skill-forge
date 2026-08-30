# skill-forge 🔥

第三方 agent skill 熔炉：把散落各处的上游 skill 融合成少数几个带路由层的自有 skill，
统一维护、统一更新，索引更干净。

## 结构

| Skill | 来源 | 说明 |
|-------|------|------|
| `godot` | gamedev-skills/awesome-gamedev-agent-skills（14 个 godot-*） | 融合为 1 个路由 skill + 14 篇 topic reference + 14 篇深层 recipe |
| `phaser` | 同上（phaser-core + phaser-arcade-physics） | 融合为 1 个路由 skill + 4 篇 reference |
| `gamedev-router` | 同上（router，重写） | 引擎探测 + 任务分派，只路由到本 repo 内实际存在的 skill |
| `game-feel` / `level-design` | 同上 | 引擎中立，原样 vendor |
| `agent-browser` | vercel-labs/agent-browser | 原样 vendor |
| `find-skills` | vercel-labs/skills | 原样 vendor |
| `tauri-pilot` | mpiton/tauri-pilot | 只取 SKILL.md（原 skill 自包含，不依赖其 repo 文件） |

## 安装 / 更新

```bash
npx skills add -g Crescent617/skill-forge        # 首次安装
npx skills update -g -y                          # 更新（比对远端 hash）
```

## 设计约定

- 只有顶层 `skills/<name>/SKILL.md` 进索引；`references/` 永不进索引，按需加载。
- 融合 skill 的 SKILL.md 只做路由表，正文全在 references 里。
- topic reference 内的交叉引用一律指向 `references/<topic>.md`，不再引用旧 skill 名。
