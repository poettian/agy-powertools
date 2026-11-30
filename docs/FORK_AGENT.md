# Fork 维护与交接指南（Agent 参考）

本仓库（`poettian/agy-powertools`）是基于上游 `WhiteBr1ck/agy-powertools` 维护的精简版 Fork。后续接手开发、升级或同步上游代码时，请严格遵循本文档的定位与约束。

## 1. 核心定位与设计原则

**只保留纯读取与前端展示类功能，不改动 Antigravity 原生能力与发往后端的请求。**

- 界面增强仅作用于本地 DOM 渲染、样式排版、动效与本地会话/用量数据统计展示。
- 严禁向发往 Gemini / Antigravity 后端的对话请求注入 Prompt、改写上下文上限、包裹消息发送流程、注册额外 MCP 服务或通过 `rules/` 注入系统规则。
- 严禁引入后台定时轮询客户端/后端接口的行为。

## 2. 功能边界

### 保留的能力
- **顶部管理页签**：`概览 | 请求事件 | 错误事件 | 额度 | 价格 | 设置` 全部保留。
- **设置页分类（仅 3 项）**：
  1. `常规与外观`（`general`）：启用开关、界面语言、本地字体、紧凑排版、用户消息气泡着色、标题栏快捷概览。
  2. `动效与侧栏`（`beams`）：输入框流光、输入框额度光环、侧栏运行中流光、侧栏进行中分组、项目显示会话数、任务栏未读提醒、会话目录、保持概览、窄窗口固定概览。
  3. `统计与进度`（`features`）：费用口径、Token 单位、币种、上下文圆环、速度与统计、底栏指标样式、任务进度、概览显示账号额度、输入框额度指示器、子智能体统计、每轮用时、每轮底栏统计。
- **关于与手动更新**：设置页底部保留「关于 / 检查更新」卡片，更新源指向 `https://github.com/poettian/agy-powertools`，`autoCheckUpdates` 默认关闭，仅手动点击检查更新时请求 GitHub。
- **macOS 自动启用**：`macAutoRelaunch` 在默认配置中保持开启，确保正常启动原版 Antigravity 时可带调试端口自动启用插件。

### 禁用的能力
以下类别不提供入口，并在配置层强制锁死关闭：
- **会话增强**：阶段汇报（`stageUpdates`）、并行检索与读取（`efficientIO`）、全文检索（`sessionSearch`）、分支会话（`responseBranch`）、原位消息编辑（`messageEdit`）、文件右键菜单（`fileContextMenu`）、SSH 粘贴识别（`sshCommandPaste`）、长文本粘贴转附件（`pasteCollapse`）、拖拽文件夹建项目（`sidebarFolderDrop`）。
- **账号与网络**：多账号切换、侧栏切号器、自动切号、免 TUN 独立代理。
- **系统与维护（非展示类）**：上下文目标覆盖（`contextLimit`）、多设备用量同步。
- **高级功能**：思维过程翻译、输入框意图预测、外部子智能体与自定义供应商。

## 3. 关键定制实现与原因

### 3.1 为什么保留上游底层模块文件
`lib/accounts.mjs`、`lib/proxy.mjs`、`lib/usage-sync.mjs`、`lib/translator.mjs`、`lib/intent-predictor.mjs`、`lib/external-agent.mjs` 等底层文件保留在仓库中，仅通过配置层锁死关闭并隐藏 UI 入口。

**原因**：将 Fork 的改动收敛在极少数核心文件内，确保后续 `git fetch upstream` 同步上游适配新版 Antigravity 时，合并冲突最小化且不破坏 `sidecar` 的模块导入链。

### 3.2 关键文件说明
| 文件 | 本 Fork 的关键实现 |
| --- | --- |
| `project.json`、`package.json` | 仓库与更新源指向 `https://github.com/poettian/agy-powertools` |
| `lib/settings.mjs` | `autoCheckUpdates` 与所有非展示项默认 `false`；`normalizeSettings()` 通过 `LOCKED_DISABLED_SETTINGS` 强制锁死禁用项，防止旧配置或手动编辑重新激活 |
| `lib/native-panels.js` | `SETTINGS_CATS` 与 `settingsCategories` 仅保留 `general` / `beams` / `features`（标题为「统计与进度」）；`sections` 仅保留对应的三个纯展示分组 |
| `lib/native-ui.js` | 同步精简 `defaults`；实现本地额度快照缓存与按需触发逻辑（见 3.3）；输入框流光（`composerWorkingBeam`）开启后常驻显示 |
| `lib/native-client.js` | `installRequestOverrides()` 仅在存在配置覆盖或编辑态时才包裹 `sendService.sendUserCascadeMessage`，默认保持客户端原生发送函数不变 |
| `lib/package.mjs` | `PACKAGE_ITEMS` 与 `required` 均不包含 `rules` 与 `mcp_config.json`，仓库中不存在 `rules/` 目录和 `mcp_config.json` |

### 3.3 额度缓存与按需拉取机制（`lib/native-ui.js`）
- **本地缓存**：每次成功通过客户端内置 RPC `retrieveUserQuotaSummary` 拉取额度后，将序列化后的 `{ email, fetchedAt, groups }` 写入 `localStorage`（键名 `agy_powertools_quota_cache_v1`）；客户端重启时优先从该缓存恢复显示。
- **自动触发条件**：不存在 60s / 150s 定时轮询。仅当 `options.enabled && options.composerQuota`（「输入框额度指示器」开启）时，才在以下两种时机自动触发内置 RPC：
  1. 本地无有效缓存数据（首次开启开关或缓存为空时）；
  2. 用户发送消息并等待 Antigravity 响应完毕后（`turnJustFinished`），触发一次 `forceRefresh: true` 刷新并回写本地缓存。
- **手动刷新**：用户在界面主动点击刷新按钮时仍可触发一次查询。

## 4. 同步上游与交付核对清单

每次合并上游（`upstream/main`）或修改本仓库后，请逐项核对：

1. **检查仓库文件**：确认 `rules/` 目录与 `mcp_config.json` 未被重新引入。
2. **检查默认与锁定配置**：确认上游新增的任何改动客户端能力、注入 Prompt 或发起外网/后端请求的设置项已加入 `lib/settings.mjs` 的 `LOCKED_DISABLED_SETTINGS` 与 `lib/native-ui.js` 的 `defaults`。
3. **检查设置页 UI**：确认 `lib/native-panels.js` 仅展示 `常规与外观`、`动效与侧栏`、`统计与进度` 与底部「关于」卡片。
4. **检查额度拉取**：确认 `lib/native-ui.js` 中没有恢复定时轮询，所有自动 `refreshAccount` 调用均受 `options.composerQuota` 与缓存/响应完成条件约束。
5. **本地验证与覆盖安装**：
   ```sh
   # 语法与打包校验
   node --check lib/settings.mjs lib/native-panels.js lib/native-ui.js lib/native-client.js lib/package.mjs
   node -e "import('./lib/package.mjs').then(m => console.log(m.collectPackage('.').files.length))"

   # 本地覆盖安装
   sh ./install.sh
   ```
