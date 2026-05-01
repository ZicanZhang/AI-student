# AI 接力上手指南

## 1. 先看什么

1. `产品优化总表.md`
2. `产品使用说明.md`
3. `API 边界说明.md`
4. `docs/records/项目执行台账.md`
5. 只在需要时再看：
   - `app/server.js`
   - `app/lib/action-center.js`
   - `app/lib/normalize.js`
   - `app/lib/veriguide.js`
   - `scripts/bb_courses_probe.js`

文档总索引：

- `docs/README.md`

## 2. 当前产品事实

- 这是一个本地课程任务台，不是单纯脚本集合
- 当前地址：`http://127.0.0.1:3210`
- 当前移动入口：`http://127.0.0.1:3210/m`
- 当前健康入口：`http://127.0.0.1:3210/healthz`
- 当前稳定接口入口：
  - `GET /api/meta`
  - `GET /healthz`
  - `GET /api/control`
  - `GET /api/delegation`
  - `GET /api/delegation/jobs/:id`
  - `GET /api/mobile`
  - `GET /api/status`
  - `GET /api/state`
  - `POST /api/submit`
- 当前稳定执行动作：
  - `scan.quick`
  - `scan.full`
  - `submit.veriguide`
  - `submit.blackboard_native`
- 最近实测基线：
  - 轻量扫描：`2026-04-16 08:26`，约 `55.2` 秒
  - 全量扫描：`2026-04-16 03:24`，约 `318.5` 秒
- 当前稳定状态：
  - 监控课程 `6`
  - 公告 `2`
  - 作业 `20`
  - 资料 `39`
  - 已识别提交 `6`
  - 作业覆盖率 `100%`
  - 明确未提交 `2`
  - 待核验 `0`

## 3. 开源与联调入口

- 导出命令：`npm run export-sample`
- 脱敏样本目录：`data/examples`
- 说明文件：`data/examples/README.md`

## 4. 接手动作

1. 先看 `产品优化总表.md`，不要从旧聊天或零散文档里找 backlog
2. 检查 `artifacts/app-server.pid`，确认服务是否在跑
3. 先看 `/healthz`，再打开 `/api/meta`、`/api/control`、`/api/delegation`、`/api/mobile`、`/api/status`
4. 如需核验提交通道，补看 `/api/submit` 合同，以及 `submit.veriguide` / `submit.blackboard_native`
   - 优先用 `dryRun=true` 验证 Blackboard native 页是否可操作，确认通道没问题后再决定是否做真实上传
5. 先看 `/api/meta.access`
6. 如果桌面提交通道不可用，先看 `/api/status.submitReadiness` 或 `/healthz.submitReadiness`
7. 需要真实性复验时，先跑 `node scripts/smoke-check.js`
8. 再决定是做轻量扫描、全量扫描，还是 VeriGuide / Blackboard native 提交链路验证

## 5. 当前下一批

- `P3-02` 第四阶段：provider adapter / 回执 UI 与自动回收
- `P3-04` 共享 token 向正式鉴权升级
- 历史编码异常文本继续按维护项定点清洗
