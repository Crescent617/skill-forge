---
name: xhs-cli
description: 用本机 xiaohongshu-cli（xhs 命令）操作小红书账号：登录/换号、发图文笔记、删笔记、点赞/收藏/评论/回复、搜索、热榜、自己笔记与通知、用户主页。当需要登录或重登小红书、发/删小红书笔记、用小红书账号互动、xhs 报 not_authenticated/300012/验证码时使用。发来小红书链接求核实笔记里的论文推荐是否属实时，读 references/note-verify.md。
---

# xhs-cli

`xhs` 走签名 API，登录态存本地配置目录：7 天 TTL 后自动尝试从浏览器刷新，抓不到继续用旧的。当前账号：`xhs status`。

## 登录 / 换号

```bash
xhs login --qrcode   # 弹出 Camoufox 有头窗口，二维码在窗口页面里
```

- 用 App 扫窗口里的码；遇滑块在窗口里拖。前提：人能看本机屏幕。
- 完成判据：`xhs status` → `authenticated: true`。
- 换号先 `xhs logout`。
- 本机出口 IP（北京电信 1.202.114.117）在小红书风控名单，纯 HTTP 扫码不可用：扫码确认后最后一步被逐请求滑块验证码拦，每次重试都发新 uuid，过一个不解除。照上面命令走，不要换方法。

## 常用命令

```bash
xhs post --title "标题" --body "正文" --images /abs/path.png [--topic 话题] [--private]
xhs delete <note_id>          # 删笔记
xhs my-notes                  # 自己的笔记列表
xhs search "关键词"           # 搜索笔记
xhs read <URL或note_id>       # 读单篇
xhs comments <note_id> [--all]  # 评论
xhs comment <note_id> "文本"  # 发评论
xhs reply <note_id> <comment_id> "文本"
xhs like <note_id> / xhs favorite <note_id> / xhs follow <user_id>
xhs hot [--category] / xhs feed / xhs notifications / xhs favorites
xhs user <user_id> / xhs user-posts <user_id>
```

完成判据：输出 `ok: true`；发帖后再用 `xhs my-notes` 确认。

## 配图

发笔记要本地图片，没有现成图时用 SVG→headless Chrome 渲染：

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --disable-gpu --screenshot=/tmp/out.png --window-size=1080,1440 file:///tmp/card.svg
```

`--screenshot` 要绝对路径；新版 Chrome 要 `--headless=new`。

## 风控

- 匿名抓页面会被 300012「IP at risk」拦（按出口 IP 信誉判，给域名加 DIRECT 规则不解决）；读正文用 references/note-verify.md 里的直连匿名 curl，`xhs read` 作后备。
- 出现 `Captcha required` / 461/471 = 该接口被逐请求拦验证码：停止重试，等人到屏幕前过滑块。

## 评论监听（xhs-watch）

- `scripts/xhs_watch.py` + cron job `xhs-watch`（每 10 分钟）：扫 `my-notes` 全部笔记 + `~/.yomi/state/xhs-watch/watchlist.tsv`（他人笔记，URL+标题制）的新评论。
- note_id → session 路由走 `yomi rpc ext_route '{"source":"xhs","key":"<note_id>"}'`（yomi 重建后新名 `route_session`，旧名仍兼容；懒建、持久、并发安全）；新评论 lark 推给李华儒 + `yomi session send` 注入该 note session。
- 已见评论 id 存 `state/xhs-watch/seen/<note_id>.json`；`--init` 播种不通知。风控/掉登录 → 飞书告警（1 小时节流）。
- xhs 无私信接口，私聊纯盲区。

## 核实笔记论文宣称

发来 xhslink 短链/笔记截图求「核实一下」「精读」「学一下加判断」时，读 **references/note-verify.md**：直连 curl 写法、`__INITIAL_STATE__` 解析路径、论文四栏对表、交付格式都在里面。
