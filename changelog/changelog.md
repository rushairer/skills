# Changelog Skill

基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 规范维护项目的 CHANGELOG.md。

## 触发条件

- 当用户提交 git 变更时自动触发
- 当用户手动请求更新 changelog 时触发
- 当用户请求发布新版本时触发

## 核心规范

### 文件头模板

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
```

### 变动类型

| 类型 | 说明 | 何时使用 |
|------|------|----------|
| **Added** | 新添加的功能 | 新特性、新页面、新组件 |
| **Changed** | 对现有功能的变更 | 重构、UI 调整、行为修改 |
| **Deprecated** | 已不建议使用、即将移除的功能 | 标记未来将删除的功能 |
| **Removed** | 已移除的功能 | 删除功能、移除依赖 |
| **Fixed** | Bug 修复 | 修复崩溃、修复显示问题 |
| **Security** | 安全性改进 | 修复漏洞、加强认证 |

### 格式规则

1. **日期格式**：ISO 8601（`YYYY-MM-DD`）
2. **版本排序**：新版本在前，旧版本在后
3. **语义化版本**：遵循 SemVer（MAJOR.MINOR.PATCH）
   - MAJOR：不兼容的 API 变更
   - MINOR：向下兼容的功能新增
   - PATCH：向下兼容的 Bug 修复
4. **条目格式**：每个变动以 `- ` 开头，用句号结尾
5. **分组**：同类型变动归入同一 `###` 区块
6. **Unreleased 区块**：始终保留在文件最顶部

### 版本区块结构

```markdown
## [Unreleased]

### Added
- 新增功能描述。

### Fixed
- Bug 修复描述。

## [1.2.0] - 2026-05-31

### Added
- 已发布的新功能。

### Changed
- 已变更的功能。
```

### 版本链接格式

```markdown
[unreleased]: https://github.com/owner/repo/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/owner/repo/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/owner/repo/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/owner/repo/releases/tag/v1.0.0
```

## 工作流程

### 1. 检测 CHANGELOG.md

- 不存在 → 创建新文件，写入文件头
- 已存在 → 读取当前内容

### 2. 分析变更

- `git diff --staged` 分析暂存区变更
- `git log --oneline -10` 了解最近提交风格
- 根据变更内容判断类型（Added/Changed/Fixed 等）

### 3. 更新 [Unreleased] 区块

- 将新条目插入对应分类下
- 如果该分类不存在，创建新的 `### Type` 区块
- 条目面向用户（非开发者也能理解）

### 4. 发布版本（用户主动请求时）

1. 确定版本号（用户指定或根据变更推断）
2. 将 `[Unreleased]` 内容移至 `## [X.Y.Z] - YYYY-MM-DD`
3. 清空 `[Unreleased]`（保留区块头）
4. 更新版本比较链接

## 条目编写原则

### 好的条目

```markdown
### Added
- 支持通过相机扫描条形码添加物品。

### Fixed
- 修复在 iPad 上 TabView 显示异常的问题。
```

### 不好的条目

```markdown
### Added
- feat: add barcode scanning (#123)   # git commit 风格，不要这样写
- fix typo in scanner view            # 太琐碎
- update dependencies                 # 不面向用户
```

## 版本号推断规则

- 有 **Removed** 或不兼容变更 → MAJOR +1
- 有 **Added**（新功能） → MINOR +1
- 只有 **Fixed** / **Security** → PATCH +1
- 只有 **Changed**（非破坏性） → MINOR +1
- 有 **Deprecated** → MINOR +1

## 特殊标记

- 撤回版本：`## [0.0.5] - 2014-12-13 [YANKED]`
- 未发布：`## [Unreleased]`

## 注意事项

- 不要自动删除已有的 changelog 条目
- 每次只更新 `[Unreleased]` 区块
- 条目使用项目的主要语言（跟随项目已有风格）
- 条目是写给人看的，不是 git 日志的堆砌
