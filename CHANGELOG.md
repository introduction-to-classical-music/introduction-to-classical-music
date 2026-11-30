# Changelog

本项目遵循 `SemVer`（语义化版本）。

# Changelog

本项目遵循 `SemVer`（语义化版本）。

## [0.1.3] - 2026-11-30

### Added

- 歌剧版本标题规则改为「指挥 - 乐团/合唱 - 核心主演（最多 3 位） - 日期」，与列表、详情页、网站保持一致。
- 版本条目支持多封面：主图 + 缩略图切换（详情页与手动微调区）。
- 检索目录新增「按歌手」，支持按声部（女高音/女中音/女低音/男高音/男中音/男低音/未标注）筛选；人物新增 `voiceType` 字段与表单选择。
- 参与署名 3 条以上自动折叠，可展开/收起。
- 全量人物简介按维基百科重新撰写（464 条），并补充声部信息。
- 外部资源链接统一由系统浏览器打开。

### Changed

- 角色勾选框改为透明背景、无外层框线，尺寸 1.05rem；上传图片改为无边框文字入口。
- 列表/详情页年份样式与 P3-light 配色统一。

### Fixed

- 修复本地库事务备份残留导致已删除版本被恢复的问题（清理 `library-transactions` 与生成缓存）。
- 修正多处中文名显示（伦敦爱乐、柏林国家歌剧院、BBC 等）与封面归属。

## [Unreleased]

### Fixed

- 修复 0.1.2 桌面端启动器在 `sandbox: true` 下无法加载 ESM preload 的问题：三个 preload 改为 CommonJS（`.cts` → `.cjs` 构建产物）。此前 `window.desktopLauncher` 静默缺失，导致「打开维护工具 / 导入库 / 导出库 / 打开库目录」全部报 `undefined`。

### Added

- 新增 `npm run test:desktop-preload`：以真实构建产物在 `sandbox: true` 窗口中验证三个 preload bridge 注入成功（同时覆盖 asar 打包场景），并写入 0.1.2 发布 gate。

### Changed

- 维护工具改版：检索页改为目录式层级列表（作曲家 / 作品 / 版本 / 人物 / 团体），按层级分组并显示条目数；点击条目进入占满窗口的条目页，可「返回目录」。
- 维护工具顶部导航下移到「站点维护控制台」标题块底部，改为与导入/导出一致的文字按钮样式；`自动检查 / 候选审查 / 批量更新` 暂从导航隐藏（相关代码与面板保留）。
- 应用数据目录统一为 `%APPDATA%\buquanshu`（与桌面端 `userData` 一致），避免无头运行与安装版各用一个根目录、彼此看不到对方的库。

## [0.1.1] - 2026-09-19

### Fixed

- 修复启动器与维护工具活动库不同步的问题。
- 修复连续多条 library 冲突合并在第二条后被误取消的问题。
- 改进冲突条目编辑，支持显示双方完整信息并保存最终 JSON。
- 修复 `.icmlibrary` 文件导入选择器和库目录改名。
- 修复本地静态网站导出资源路径，直接打开 `index.html` 时可加载样式。
- 将目录详情导出升级为可折叠的 HTML 条目树。

### Changed

- 维护工具导出网站直接选择目标目录。
- 开发版、安装版和活动 library 的隔离检查纳入人工复测流程。

## [0.1.0] - 2026-04-19

### Added

- 建立公共发布仓库结构
- 引入 `Apache-2.0` 代码许可证与独立内容许可说明
- 新增 `bootstrap:windows`、`doctor:windows`、`package:windows` 命令
- 将 `tools/recording-retrieval-service/app/` 纳入公共仓库版本控制
- 增加 Windows 打包与环境检查 CI

### Changed

- 公共默认数据调整为空资料库
- 默认库首次启动仅注入《不全书使用手册》专栏
- Windows 公共 Release 固定为安装版，不公开个人资料库便携版
- 安装升级策略固定为同 `AppId` 覆盖安装并保留 `%APPDATA%` 用户数据

### Removed

- 从公共发布目标中移除便携版应用程序产物

### Notes

- 首发版本不提供应用内自动更新

## [0.1.2] - 2026-11-18 (release candidate)

### Security
- LLM API keys at rest use Windows DPAPI (desktop settings + RRS `llm.local.json`); owner UI no longer persists keys; GET/POST never return recoverable keys.
- Electron sandbox enabled; owner/local-site CSP and security headers; log/error redaction; RRS job TTL/body limits/AppData logs; default-library screenshot absolute path removed.
- Dependency upgrades + documented high/critical exception policy (`security/DEPENDENCY-EXCEPTIONS.md`), SBOM/third-party notices, release artifact audit gate, signing/checksum pipeline.

### Release engineering
- Version 0.1.2; Apache-2.0 license/repository metadata; ASCII `artifactName`; narrowed asar packaging (maps/.d.ts/tests/docs excluded, runtime TS kept); `npm run audit:release`, SBOM generation, signing/checksum scripts.


### Fixed

- 修复 0.1.2 桌面端启动器在 `sandbox: true` 下无法加载 ESM preload 的问题：三个 preload 改为 CommonJS（`.cts` → `.cjs` 构建产物）。此前 `window.desktopLauncher` 静默缺失，导致「打开维护工具 / 导入库 / 导出库 / 打开库目录」全部报 `undefined`。

### Added

- 新增 `npm run test:desktop-preload`：以真实构建产物在 `sandbox: true` 窗口中验证三个 preload bridge 注入成功（同时覆盖 asar 打包场景），并写入 0.1.2 发布 gate。

### Changed

- 维护工具改版：检索页改为目录式层级列表（作曲家 / 作品 / 版本 / 人物 / 团体），按层级分组并显示条目数；点击条目进入占满窗口的条目页，可「返回目录」。
- 维护工具顶部导航下移到「站点维护控制台」标题块底部，改为与导入/导出一致的文字按钮样式；`自动检查 / 候选审查 / 批量更新` 暂从导航隐藏（相关代码与面板保留）。
- 应用数据目录统一为 `%APPDATA%\buquanshu`（与桌面端 `userData` 一致），避免无头运行与安装版各用一个根目录、彼此看不到对方的库。

## [0.1.1] - 2026-09-19

### Fixed

- 修复启动器与维护工具活动库不同步的问题。
- 修复连续多条 library 冲突合并在第二条后被误取消的问题。
- 改进冲突条目编辑，支持显示双方完整信息并保存最终 JSON。
- 修复 `.icmlibrary` 文件导入选择器和库目录改名。
- 修复本地静态网站导出资源路径，直接打开 `index.html` 时可加载样式。
- 将目录详情导出升级为可折叠的 HTML 条目树。

### Changed

- 维护工具导出网站直接选择目标目录。
- 开发版、安装版和活动 library 的隔离检查纳入人工复测流程。

## [0.1.0] - 2026-04-19

### Added

- 建立公共发布仓库结构
- 引入 `Apache-2.0` 代码许可证与独立内容许可说明
- 新增 `bootstrap:windows`、`doctor:windows`、`package:windows` 命令
- 将 `tools/recording-retrieval-service/app/` 纳入公共仓库版本控制
- 增加 Windows 打包与环境检查 CI

### Changed

- 公共默认数据调整为空资料库
- 默认库首次启动仅注入《不全书使用手册》专栏
- Windows 公共 Release 固定为安装版，不公开个人资料库便携版
- 安装升级策略固定为同 `AppId` 覆盖安装并保留 `%APPDATA%` 用户数据

### Removed

- 从公共发布目标中移除便携版应用程序产物

### Notes

- 首发版本不提供应用内自动更新

## [0.1.2] - 2026-11-18 (release candidate)

### Security
- LLM API keys at rest use Windows DPAPI (desktop settings + RRS `llm.local.json`); owner UI no longer persists keys; GET/POST never return recoverable keys.
- Electron sandbox enabled; owner/local-site CSP and security headers; log/error redaction; RRS job TTL/body limits/AppData logs; default-library screenshot absolute path removed.
- Dependency upgrades + documented high/critical exception policy (`security/DEPENDENCY-EXCEPTIONS.md`), SBOM/third-party notices, release artifact audit gate, signing/checksum pipeline.

### Release engineering
- Version 0.1.2; Apache-2.0 license/repository metadata; ASCII `artifactName`; narrowed asar packaging (maps/.d.ts/tests/docs excluded, runtime TS kept); `npm run audit:release`, SBOM generation, signing/checksum scripts.
