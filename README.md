# WHYLOG

WHYLOG 是一个本地优先的 React + TypeScript ADR/MADR 工作台。它帮助独立创造者记录关键选择背后的 Why，并让结果复盘产生的未来规则回到下一次决策入口。

## 核心闭环

1. 用 Job to Be Done 判断决定是否值得进入工程。
2. 分开记录事实与假设，再比较候选方案、约束、收益、代价和风险。
3. 写明选择理由、执行确认方法、固定重审日期与条件触发器。
4. 到期后回填现实结果、证据、核心教训和未来规则。
5. 在规则库与相关规则提示中复用历史经验，并导出 MADR Markdown 或完整 JSON 备份。

## 本地运行

要求 Node.js `^20.19.0` 或 `>=22.12.0`。

```bash
npm ci
npm run dev -- --host 127.0.0.1
```

在本机浏览器打开终端打印的地址，默认是 `http://127.0.0.1:5173/`。先用示例或合成数据新建一条决策，填入选择理由与重审条件，再导出当前决策的 MADR 或用「备份全部数据」下载工作区 JSON。

## 本机验证

安装依赖后先跑类型检查、单元测试和生产构建：

```bash
npm run typecheck
npm test
npm run build
```

浏览器回归需要 Playwright 对应版本的 Chromium。第一次运行前安装：

```bash
npx playwright install chromium
npm run test:e2e
```

安装依赖和浏览器可能需要联网。浏览器测试按 [Playwright 配置](playwright.config.ts) 自行启动 `http://localhost:4173`，使用独立测试上下文，不需要先启动开发服务器，也不使用真实决策记录。自动化 WCAG A/AA 扫描不是完整的人工无障碍审计。

## 代码结构

- `src/App.tsx`：工作区状态、搜索、导入导出、保存、导航与撤销。
- `src/components/`：决策台账、规则库、编辑器、质量栏和 Markdown 预览。
- `src/lib/decision.ts`：默认值、到期判断与 v1 数据归一化。
- `src/lib/learning.ts`：只读派生规则、相关规则排序与深层 Why 搜索。
- `src/lib/storage.ts`：浏览器 `localStorage` 读取与保存。
- `tests/browser.spec.ts`：浏览器用户路径、移动端与 WCAG A/AA 回归。

## 数据边界

- 工作区保存在当前浏览器配置与站点地址（协议、主机、端口）对应的 `localStorage`，键为 `whylog.workspace.v1`。`localhost` 和 `127.0.0.1` 不共用记录。换浏览器、换地址或清理站点数据前请先导出 JSON。
- JSON 导入最多 5 MB，会替换当前工作区，不是合并。导入前建议先下载备份。MADR Markdown 是单条决策的导出，不是完整工作区备份。
- Web 工作区与仓库的历史台账分开。应用不读取或改写台账文件，也不会自动提交 Git。
- 当前不包含账号、云同步、遥测、外部数据库或多人审批流。质量栏只提示记录缺项，不判断决定是否正确。
- `Workspace.schemaVersion` 保持为 `1`，直到显式迁移器和回滚测试就位。

## 文档状态

- 当前产品规范：[docs/product-spec.md](docs/product-spec.md)
- 当前架构决策：[docs/decisions/0001-build-whylog-as-local-first-workbench.md](docs/decisions/0001-build-whylog-as-local-first-workbench.md)
- `docs/2026-05-25-decision-tracker-design.md` 与 `docs/2026-05-25-decision-tracker-plan.md` 是已被替代的 prompt-only 原型历史快照，不作为当前实现指令。

## 许可证

[MIT License](LICENSE)，Copyright © 2026 Tony Sheng (@shengdabai)。
