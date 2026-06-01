# AGENTS.md

## 项目概览

本仓库是 **GKD 订阅** 项目：用 TypeScript 编写规则，通过 `pnpm run build` 合并生成 `dist/gkd.json5`，供 [GKD Android 应用](https://github.com/gkd-kit/GKD) 导入使用。无 Web 服务、无数据库、无 Docker。

## 常用命令

| 目的 | 命令 |
|------|------|
| 安装依赖 | `pnpm install`（网络差时可用 `pnpm install --registry=https://registry.npmmirror.com`） |
| 校验订阅 | `pnpm run check`（`tsc` + `scripts/check.ts`，含 WasmGc 正则校验，需 **Node ≥ 22**） |
| 构建产物 | `pnpm run build` → 输出 `dist/gkd.json5` 等 |
| Lint | `pnpm run lint` |
| 格式化 | `pnpm run format` |

CI（`.github/workflows/pull_request_check.yml`）顺序：`check` → `format` → `lint`，并检查 git 工作区是否干净。

## 目录要点

- 订阅元数据：`src/subscription.ts`
- 应用规则：`src/apps/*.ts`（数量多，全量 `check`/`build` 通常需数秒）
- 构建输出：`dist/gkd.json5`

## Cursor Cloud specific instructions

- **无需常驻服务**：开发流程是编辑 `src/` → `pnpm run check` / `pnpm run build`；真机 E2E 需在 Android 设备上的 GKD 中导入 `dist/gkd.json5` 或 raw URL，云 VM 无法替代。
- **Node 版本**：必须 `>=22`（选择器正则校验依赖 WasmGc）。环境若自带 nvm，确认 `node -v` 满足后再跑 `check`/`build`。
- **包管理器**：使用 **pnpm**（`packageManager`: `pnpm@10.31.0`），不要用 npm/yarn 混装。
- **Git hooks**：`postinstall` 会配置 `simple-git-hooks`（pre-commit: lint-staged，pre-push: `pnpm run check`）。在 VM 上若 `.git/hooks` 未生效，可手动执行上述命令。
- **无 `test` 脚本**：自动化验证即 `pnpm run check`；不要寻找 `pnpm test`。
- **构建无 dev server**：没有 `pnpm dev`；验证环境是否就绪的标准是 `pnpm run check` 与 `pnpm run build` 均 exit 0，且 `dist/gkd.json5` 含预期订阅 `id`（当前模板为 `911`）。
