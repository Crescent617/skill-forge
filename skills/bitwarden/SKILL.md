---
name: bitwarden
description: 操作李华儒的 Bitwarden 密码库（官方 bw CLI 已登录解锁）：查条目元信息、把密码安全地喂给命令、新增/改条目、同步。Use when 用户说"查我密码库里 xxx 的密码/账号"、"帮我存个密码到 Bitwarden"、"生成个强密码存起来"、或任何要用他凭据登录别的系统的场景。
---

# bitwarden

`bw` 官方 CLI（2026.11.1）已登录 lihuaru617@outlook.com（官方云 US），库已解锁。

## 会话

- 解锁密钥在 `~/.yomi/state/bw-session`（chmod 600）。**每条 bw 命令前都要带**：
  `export BW_SESSION=$(cat ~/.yomi/state/bw-session)`
- `bw status` 回 `unlocked` 才能干活；回 `locked`/`unauthenticated` 或报 `Encryption key validation failed` → session 失效，**停下让用户重新解锁**，不要自己试密码。
- 读操作前 `bw sync --quiet` 一次（库可能刚在别的端改过）。

## 红线

- **秘密值永不进对话、永不进记忆、永不写日志**：查密码只用管道喂给消费方，如
  `bw get password <id> --session $BW_SESSION | some-command --password-stdin`；
  不得 `echo`、不得贴输出、不得存文件（用户明文要求落盘的除外，且落盘后提醒删）。
- 给用户看的只有元信息：名称、用户名、URI、条目 id。密码、TOTP 种子、安全笔记正文一律不显示。
- 改库（新增/编辑/删除条目）前先给用户看 diff 级别的内容（不含密码值），确认了再写。

## 常用命令

```sh
export BW_SESSION=$(cat ~/.yomi/state/bw-session)
bw sync --quiet                                    # 同步
bw list items --search <关键词> | jq '.[] | {id, name, login: .login.username, uri: .login.uris[0].uri}'
bw get item <id>                                   # 单条（含密码，别直接打印）
bw get password <id>                               # 只出密码，只进管道
bw get totp <id>                                   # 一次性验证码，只进管道/按需报码给用户
bw generate --length 20 --special                  # 生成强密码（值别回显，直接进 create）
bw create item --organizationid ...                # 新增（JSON 从 stdin；敏感字段不出现在命令行参数）
bw edit item <id>                                  # 改
bw delete item <id>                                # 删（先确认）
```

## 重新登录（session 失效且用户在场时）

`bw login`/`bw unlock` 是交互式的，走 tmux 起真终端；新设备会往 outlook 邮箱发 OTP——用 outlook-mail skill（himalaya）从收件箱捞最新一封「Your Bitwarden Verification Code」填进去即可，不用问用户要码。主密码问用户要，用完即弃。
