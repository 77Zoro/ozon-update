# 共享知识 — 两边 Claude 都需要知道的项目事实

> 两台机器各自写 handoff，这里放**不变的**项目关键信息。
> 如发现新的关键事实，更新此文件并 push。

## 项目路径

| 机器 | 本地源码路径 | Chrome 加载的扩展路径 |
|---|---|---|
| 家里 | `C:\Users\guangly\Desktop\AI工具\俄罗斯电商选品工作站\` (master) + `俄罗斯电商选品工作站-dev\` (dev worktree) | 稳定版加载 master 目录 |
| 公司(admin) | `C:\Users\admin\Desktop\AI\俄罗斯电商选品工作站V2.0.1\` (文件夹名滞后) | — |

## 凭证位置

所有凭证统一在: `桌面\俄罗斯电商选品工作站更新须知\`
- `key.pem` — 扩展签名私钥（**最高级**，丢失则无法更新扩展）
- `项目凭证清单_存入密码管理器后删除.txt` — 服务器密码、GitHub Token、API Key、ADMIN_KEY
- `俄罗斯电商选品工作站 · 发新版流程.md` — 部署流程参考

⚠️ 家里机器已打包: `俄罗斯电商选品工作站_全线物料_20260709.zip`(19KB,含上述全部)

## 服务器

| 项目 | 值 |
|---|---|
| IP | 120.79.22.45（阿里云深圳） |
| SSH | 密码登录 root / `&chen11zz`（**非密钥**）|
| PM2 | 进程名 `index`，重启: `pm2 restart index` |
| 代码路径 | `/root/ozon-wb-scraper/server/index.js` |
| 下载路径 | `/root/server/downloads/` |
| 端口 | 3000(HTTP) / 3443(HTTPS) / 443→3443(iptables) |

## 部署铁律

1. **更新通道:** Chrome 扩展自动更新走 **GitHub** `77Zoro/ozon-update`（raw.githubusercontent），不是服务器。
   - `manifest.json` 的 `update_url` → GitHub raw `updates.xml`
   - `updates.xml` 的 `codebase` → GitHub raw `.crx` 下载
2. **crx 命名:** 必须用**英文名**放仓库根目录（`ozon-wb-extension-vX.Y.Z.crx`），中文 raw URL 拉不到。
3. **部署顺序:** 先服务器（index.js）→ 推 crx → 推 updates.xml（推 updates.xml 才触发用户自动更新）。
4. **本地 git 无 remote:** 本地源码仓库**不配 remote**，GitHub `ozon-update` 是纯发布通道（无源码）。**禁止 merge/pull/push 打通两套 git 历史**。发布通过 `gh api` 或 `gh repo clone` 操作。
5. **版本号四对齐:** manifest.json / popup.js / server/index.js / updates.xml 版本必须一致。

## 约定

- **英文名 crx:** `ozon-wb-extension-vX.Y.Z.crx`，三处 URL 全部英文：updates.xml 的 codebase、server/index.js 的 downloadUrl、server/index.js 的 fallbackDownloadUrl。
- **Extension ID:** `dbchielglmonlbjmjhkakpoaddkdhbmn`（key.pem 决定，不可变）。
- **pm2 不是 nohup:** 正确重启 = `pm2 restart index`。
- **分支/工作树:** 家里用 `dev` worktree；公司(admin)的 `dev` 停在 V1.8.8。

## 扩展版本号关键文件

| 文件 | 版本号位置 |
|---|---|
| `manifest.json` | `"version": "X.Y.Z"` |
| `popup.js` | `CURRENT_VERSION = 'X.Y.Z'` |
| `server/index.js` | `version: 'X.Y.Z'` |
| `updates.xml` | `version='X.Y.Z'` |

## 打包 CRX

```bash
node tools/pack-crx.js . "<key.pem路径>" "releases/ozon-wb-extension-vX.Y.Z.crx"
```
Extension ID 必须输出 `dbchielglmonlbjmjhkakpoaddkdhbmn`。pack-crx 已排除 server/node_modules/updates.xml/旧crx。

---

*最后更新: 2026-07-09 | 家里机器 Claude Code*
