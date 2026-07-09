# Claude 记忆同步 — 家里/公司双机共享

> **目的:** 两台机器的 Claude Code 通过 GitHub 共享工作记录，每台都能知道对方做了什么。
> **载体:** `77Zoro/ozon-update` 仓库（私有），memory/ 目录与 crx 发布文件并存。
> **原则:** 只读对方、写入自己、共享知识放 shared/。

## 目录结构

```
memory/
├── README.md              ← 本说明
├── home-machine/          ← 家里机器的 Claude 写入
│   └── handoff.md         ← 最近一次交接笔录
├── company-machine/       ← 公司机器的 Claude 写入
│   └── handoff.md         ← 最近一次交接笔录
└── shared/                ← 两台机器共享的知识(项目事实/规则)
    └── knowledge.md       ← 项目关键信息(路径/凭证位置/约定)
```

## 工作流(两台机器通用)

### 开始工作前(CHECK-IN)
```bash
cd claude-memory-sync && git pull
```
然后读对方机器的 `handoff.md` + `shared/knowledge.md`，知道对方做了什么、当前项目状态。

### 结束工作前(CHECK-OUT)
在 `memory/<本机>/handoff.md` 写入本次工作交接笔录，然后:
```bash
cd claude-memory-sync
git add memory/ && git commit -m "handoff: <本机> — <简要描述>" && git push
```

## 交接笔录格式(handoff.md)

```markdown
# 交接笔录 — <机器名>

## 做了什么(YYYY-MM-DD)
- 具体改动1
- 具体改动2

## 当前版本/状态
- 源码版本: VX.X.X
- 部署状态: 已部署/待部署

## 待办/注意事项
- 下一个人需要知道的事
- 未完事项

## 本次产生的记忆文件
- 新增或更新的记忆文件名
```
