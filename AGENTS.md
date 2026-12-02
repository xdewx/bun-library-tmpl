# 开发代理指南

本仓库是 TypeScript 库模板；生成项目后应替换 `package.json` 的名称、版本、描述、仓库与发布元数据，并按实际 API 替换 `src/` 和 `tests/` 中的示例。保留需要的导出、类型声明、构建和测试配置，按目标项目调整许可证与文档。

- `src/index.ts` 是 `build.ts` 的库入口；对外 API 从这里导出，`tests/` 覆盖对应行为。根 `index.ts` 是源码转出入口，发布入口由 `package.json` 的 `exports` 决定。
- 按 [README](README.md) 使用 Bun：`bun test` 运行测试，`bun run lint` 检查代码，`bun run build` 先由 `build.ts` 产出 ESM/CJS，再由 TypeScript 的 `tsconfig.build.json` 输出声明。`bunfig.toml` 配置测试预加载 `happydom.ts` 和覆盖率；不要假设生成库只能在 Bun 运行，目标运行环境取决于 API 和依赖。
- 修改公开 API 后检查 ESM、CJS、类型声明与 `package.json` 的 `exports` / `files` 是否一致；发布前检查实际包内容和目标运行环境的导入。`prepublishOnly` 会构建，`release` 的定义见 `package.json`，发布由维护者单独决定。
