# 社区分支：国际版每日签到

本分支来自 `BK66666666/dsh-connect-workbuddy` fork，基于上游最新 `main`（含 #534 等已合入修复），额外启用 WorkBuddy AI 5.12.5+ 的每日签到（`/v2/billing/meter/checkin-activity-status` → `/daily-checkin`，`www.workbuddy.ai`）。

## 与上游的差异

- 上游 `dingminhua/dsh-connect-workbuddy` 在 #521 / #440 / #462 / #490 / #496 以「官方活动规则禁止通过脚本、外挂、插件或接口调用领取国际版签到/奖励」为由关闭了同类 PR；本分支**不向上游提交**，仅供社区/本地自行使用。
- 国内版签到与自动签到仍是上游主线原有能力，本分支未改其逻辑。
- 国际版签到默认仍为关（`autoCheckin: false`），需在账号池设置里显式开启；只读凭据按 `owner` 跳过规则不变。

## 本地安装

```powershell
dsh plugin --profile desktop add "https://github.com/BK66666666/dsh-connect-workbuddy.git#community/global-checkin"
```

或在已克隆的仓库执行 `pnpm install && pnpm run build`，把构建产物替换到 profile 的 `node_modules/dsh-connect-workbuddy` 后重启 DSH。

## 验证

- `typecheck` / `check-pii` 通过；`tests/issue521-global-checkin.spec.ts` 等 4 个测试文件 93 passed。
