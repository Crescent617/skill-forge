# skill-forge 🔥

第三方 agent skill 熔炉，也是**我自己迭代 skill 的主场**——自产 skill 直接放这里，
`~/.agents/skills/` 和工作区 `.agents/skills/` 里的对应条目一律 symlink 到本 repo
（一处改、处处生效，禁止在 symlink 目标之外维护副本）。规则（用户拍板 2026-08-30）：

> 以后要装第三方 skill，一律不直接 `skills add` 上游——先吸收进本 repo
> （独立成条，或并入现有路由 skill 的 references），push 后从 forge 安装/更新。

## 吸收新 skill 的流程

1. 读一遍上游内容，判断归置：触发面独立 → 新顶层 skill；属于已有主题 → 并进对应
   路由 skill 的 `references/` 并在其路由表加一行（含 deep 指针，引用链只一层）
2. 遵循 `writing-great-skills` 规范改写（description = 干什么 + 触发词，不概括流程）
3. push，然后 `npx skills update -g -y`（已有条目）或
   `npx skills add Crescent617/skill-forge -g -y -s <name>`（新条目）
4. 若曾直接装过上游版本，先 `npx skills remove -g -y <name> </dev/null` 清台账

## 结构

| Skill | 来源 | 说明 |
|-------|------|------|
| `gamedev` | gamedev-skills/awesome-gamedev-agent-skills（全部 16 个） | 熔成 1 个总路由：引擎探测 + godot/ 28 篇 + phaser/ 4 篇 + game-feel + level-design，全部按需加载 |
| `agent-browser` | vercel-labs/agent-browser | 原样 vendor |
| `find-skills` | vercel-labs/skills | 原样 vendor |
| `tauri-pilot` | mpiton/tauri-pilot | 只取 SKILL.md（原 skill 自包含，不依赖其 repo 文件） |
| `xhs-cli` | 自产（本机实战） | 小红书 CLI 全操作：登录/换号唯一路径、发帖/互动/删帖、风控红线；`references/note-verify.md` = 笔记论文宣称核实产线（含绕过 300012 的直连抓取） |
| `sci-figure` | nature-figure + scipilot-figure-skill 合并 | 路由 skill：给数据问怎么画 → `references/scipilot/`（EDA+选图顾问+中文期刊）；出出版级整图 → `references/nature-figure/`（Nature 版式、R、多面板复合图）。两棵子树原样 vendor |

## 安装 / 更新

```bash
npx skills add -g Crescent617/skill-forge        # 首次安装
npx skills update -g -y                          # 更新（比对远端 hash）
```

## 设计约定

- 只有顶层 `skills/<name>/SKILL.md` 进索引；`references/` 永不进索引，按需加载。
- 融合 skill 的 SKILL.md 只做路由表，正文全在 references 里。
- topic reference 内的交叉引用一律指向 `references/<topic>.md`，不再引用旧 skill 名。
