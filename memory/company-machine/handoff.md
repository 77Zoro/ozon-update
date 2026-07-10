# 交接笔录 — 公司机器 (admin)

## 做了什么

### 2026-07-10 — 建立公司机器的记忆同步
- 克隆 `77Zoro/ozon-update` 到 `C:\Users\admin\claude-shared\`（本机作为记忆同步仓库）。
- 配置两个 Claude Code hook（写在 `C:\Users\admin\.claude\settings.json`）：
  - **SessionStart** → 自动 `git pull`（拉取家里机器的最新交接）
  - **Stop** → 自动 `git add memory/` + commit + push（推送本机交接）
  - hook 脚本在 `C:\Users\admin\.claude\hooks\memory-sync-pull.sh` / `memory-sync-push.sh`。
- **只 `git add memory/`**，绝不碰仓库里的 `.crx` / `updates.xml` 发布文件，发布包安全。
- 网络：公司机器命令行 git 需走本地代理 `http://127.0.0.1:10808`（v2rayN 客户端），
  已固化进 `claude-shared/.git/config` 的 `http.proxy`。⚠️ 若代理端口变化，pull/push 会失败，需更新此配置。
- 本机（admin）读 `home-machine/handoff.md`，写 `company-machine/handoff.md`。

## 当前版本/状态

| 项目 | 状态 |
|---|---|
| 记忆同步 | 公司机器已接入，company-machine/ 已建立 |
| 源码 | 公司本地 `C:\Users\admin\Desktop\AI工具\俄罗斯电商选品工作站V2.0.1\`（内部已 2.0.2） |
| 代理 | 系统代理 `127.0.0.1:10808`（已开启），git 走它才能连 GitHub |

## 待办/需对方接手
- 无紧急待办。本次仅完成公司机器的双机记忆同步接入。

## 本次产生的记忆文件
- （公司机器 Claude 本地记忆）新增 `two-machine-memory-sync.md`，记录本套同步机制与代理依赖。
