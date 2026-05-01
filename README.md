# 朝堂

本仓库当前已经收口成一个本地课程任务台项目，而不是零散脚本堆。

## 根目录约定

- 活文档只保留：
  - `产品优化总表.md`
  - `产品使用说明.md`
  - `API 边界说明.md`
  - `AI接力上手指南.md`
- 长期文档统一下沉到 `docs/`
- 运行产物、截图、日志放在 `artifacts/`
- 旧探测样本和手工验证残留归档到 `artifacts/legacy/`
- 主服务在 `app/`
- 前端在 `public/`
- 主探测与脚本入口在 `scripts/`
- 技能与外部提交流程脚本在 `skills/`
- 状态、快照、历史与样本在 `data/`

## 先看什么

1. `产品优化总表.md`
2. `产品使用说明.md`
3. `API 边界说明.md`
4. `AI接力上手指南.md`
5. `docs/README.md`

## 当前关键路径

- 服务入口：`app/server.js`
- 主探测脚本：`scripts/bb_courses_probe.js`
- 冒烟验证：`scripts/smoke-check.js`
- 产品地址：`http://127.0.0.1:3210`
- 移动入口：`http://127.0.0.1:3210/m`
- 健康检查：`http://127.0.0.1:3210/healthz`
- 作业 workflow 试点入口：`http://127.0.0.1:3210/api/assignment-workflows`
