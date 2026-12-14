# 项目基本信息与协作规则

## 项目框架

- 这是一个面向 macOS 的 Tauri 桌面应用，产品名为 Lake Catch，目标是读取 Lake 设计稿并通过本地 MCP 提供给 AI 工具使用。
- 前端位于 `apps/desktop`，使用 React、TypeScript、Vite 和 Tauri JavaScript API。
- 原生桌面层位于 `apps/desktop/src-tauri`，使用 Rust、Tauri 2 和 Tokio；macOS 相关能力通过 WebKit 和 Objective-C 绑定实现。
- `packages/` 是 pnpm workspace：
  - `lake-adapter`：Lake 页面和设计数据适配。
  - `design-model`：设计节点、样式和资源等领域模型。
  - `storage`：本地设计数据和 context 的持久化。
  - `protocol`：浏览器扩展、桌面端和 MCP 之间共享的协议类型。
  - `mcp-server`：提供给 AI 工具调用的 MCP 服务。
  - `browser-extension`：浏览器扩展及其 native messaging 通道。
- `scripts/` 保存 MCP bundle 准备、应用签名、构建验证和选择逻辑测试脚本；`docs/` 保存产品、架构、存储和开发说明。

## 基本准则

- 先判断改动属于前端、Rust/Tauri、某个 workspace 子包，还是构建/发布脚本，再把修改限制在对应边界内。
- 优先复用已有的协议类型、领域模型和适配器逻辑；跨包数据结构变化时，先检查 `packages/protocol` 以及所有引用方。
- Tauri 命令、MCP 工具和浏览器通信属于跨边界接口，修改时要同时检查调用方、错误处理和兼容性。
- 不把设计稿原始数据、用户会话、下载文件或构建产物提交到 Git；遵循现有 `.gitignore` 和本地存储约定。
- 修改后运行与范围匹配的检查：Rust 改动运行 `cargo fmt`、相关 `cargo test`；前端或 workspace 包改动运行 `pnpm check` 或对应包的类型检查；构建流程改动运行对应构建或验证脚本。
- 交付时说明改了什么、为什么改、实际运行了哪些验证；不要把未运行的检查写成已通过。

## 版本规则

1. **版本按组件分开维护。** 修改主程序功能时，只升级主程序相关版本（根目录 `package.json`、`apps/desktop/package.json`、Tauri/Rust 版本及其必要的锁文件）；只有修改并发布对应子包或浏览器扩展时，才升级该组件自己的版本号。不要为了保持所有组件版本一致而批量修改无关组件。
