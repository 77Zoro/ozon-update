# 交接笔录 — 家里机器

## 做了什么

### 2026-07-08 — V2.0.1 完整部署
- **接收 admin 的 V2.0.1 ZIP**，发现《部署交接-V2.0.1.md》多处路径/方法错误，纠正后完成部署。
- 纠正的关键问题:
  - 交接文档漏了 **GitHub 更新通道**(扩展自动更新走 `77Zoro/ozon-update`，不是服务器)
  - crx 命名错误: admin 用了中文 `releases/` 子目录 → **英文原始 URL 不可用**(实测证实) → 全线改为英文名 `ozon-wb-extension-v2.0.1.crx` 放根目录
  - 服务器是**密码登录** root/`&chen11zz`(**非密钥**，deploy.js 的密钥认证过时)
  - 服务器用 **pm2**(进程名 `index`)/交接文档写的 nohup+fuser 是错的
  - 对接路径 `/root/ozon-wb-scraper/server/index.js`(非 /root/server/)
- 部署结果: crx 已推 GitHub + 服务器 index.js 已升级 2.0.1 → **V2.0.1 已上线，用户 Chrome 自动更新生效中**。
- 本机源码 git 仓库同步到 V2.0.1(commit 3d9dda1)，master 保持稳定版。

### 2026-07-08 — 建立 dev 工作流 + 工作树
- 用户习惯: **不直接改稳定版**，先在工作副本/分支改需求，确认后合并发版。
- 设立 `dev` 分支 + `git worktree` 把 dev 检出为 `俄罗斯电商选品工作站-dev\` 文件夹(两个文件夹并存、共享 git 历史)。
- 记忆文件: `russia-ecommerce-dev-workflow.md` 记录了完整流程。

### 2026-07-08 — MPSTATS 数据供给地图（与用户协同）
- 用户拿到 admin 的《改进方案-冬季选品实战驱动.md》(针对 V2.0.0 源码，6 项建议)。
- 用户定调:**先确认 MPSTATS 到底提供什么数据，再规划改造；中间配合测试，验证通过再改代码。**
- 产出 `MPSTATS数据供给地图-OZON-WB.md`(完整平台对照表)，含:
  - OZON/WB 双平台全量 MPSTATS 端点盘点(大盘/单品/品牌/卖家级)
  - 对照工作站现状(走 API / 抓网页 / 未用)逐一标记
  - 发现的关键问题:
    1. **OZON 单品关键词不是没权限(405)，是用错了 POST(GET 才对)** ← 已被 mpstats 文档 + CLI 实测双重证实
    2. **动销率数据一直在手**(category/categories 的 percent 字段)，只是没格式化
    3. **大盘关键词/价格段 MPSTATS 都有 API，现在却在抓网页**
    4. **WB 地理有大盘级 API(OZON 没有)**
    5. **WB 价格段只在 category/* 层**(按路径 key)，subject/* 层没有
  - 5 个待 live 实测确认的开放问题(Q1-Q5)
  - 含 Stage 对应章节(大盘→Stage1，单品→Stage3)
  - 可改项清单留了「站长方案」空位等用户填写

### 2026-07-09 — V2.0.2 源码接收
- 收到 admin 的 V2.0.2 ZIP(19.6MB,含源码+记忆)。
- 分析结果: V2.0.2 是**UI/交互优化版**(Stage3 单体删除、Stage2 按钮修正、Stage1 文件夹重命名)**不是数据供给地图的 API 化改造**。两条轨道独立。
- admin 记忆中有重要规则与教训(已纳入 shared/knowledge.md):
  - 仓库结构铁律:禁止 merge/pull/push 打通本地源码与 GitHub
  - 沟通教训:需求要先复述确认再动手

### 2026-07-09 — 记忆同步方案建立
- 用户需求:公司机器的 Claude 和家里机器的 Claude 互相知道做了什么。
- 方案:以 `77Zoro/ozon-update` 仓库的 `memory/` 目录为共享空间 — 两台机器各自写 handoff → push → 对方 pull 即知。
- 已建立本目录结构并推 GitHub。

## 当前版本/状态

| 项目 | 状态 |
|---|---|
| 源码版本 | V2.0.1(已部署) + V2.0.2 源码已在 ZIP 中(未部署) |
| 服务器 | 运行 V2.0.1(120.79.22.45:3000) |
| GitHub 更新 | 发布 V2.0.1 crx + updates.xml |
| 本地仓库 | master=V2.0.1(已提交), dev worktree 就绪 |
| 数据供给地图 | 文档已完成，等用户填「站长方案」 |

## 待办/需对方接手

1. **用户需填写** `MPSTATS数据供给地图-OZON-WB.md` 第五节的「站长方案」列(每项怎么做的初步想法)
2. 方案填完后进入可行性讨论 → live 实测(Q1-Q5) → 改代码
3. **V2.0.2 是否先发版?** admin 已改好 UI 改动(Stage3删除/Stage2按钮/Stage1命名)，可先落地，与数据供给地图改造不冲突
4. 公司机器第一次使用时，clone `77Zoro/ozon-update`(或 pull)，读本 handoff + shared/knowledge.md

## 本次产生的记忆文件(本机)

- `russia-ecommerce-workstation.md` — 已更新到 V2.0.1（含部署真相/英文名约定/GitHub通道）
- `russia-ecommerce-dev-workflow.md` — 新建（dev worktree 工作流）
