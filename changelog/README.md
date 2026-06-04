# Changelog Skills

基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 规范的更新日志管理技能。

## 技能列表

| 技能 | 用途 |
|------|------|
| [changelog](./changelog.md) | 维护 CHANGELOG.md，遵循 Keep a Changelog 规范 |

## 快速使用

### 更新 Unreleased

在提交代码前，让 Claude 更新 CHANGELOG.md：

```
帮我更新 CHANGELOG.md，把这次的改动记录到 Unreleased 区块
```

### 发布新版本

当准备发布时：

```
发布 v1.2.0，把 Unreleased 的内容移到新版本区块
```

### 自动推断版本号

```
根据 CHANGELOG.md 的内容，建议下一个版本号
```

## 规范摘要

- 遵循 [Keep a Changelog 1.0.0](https://keepachangelog.com/zh-CN/1.0.0/)
- 遵循 [Semantic Versioning](https://semver.org/)
- 变动类型：Added / Changed / Deprecated / Removed / Fixed / Security
- 日期格式：ISO 8601（YYYY-MM-DD）
- 新版本在前，旧版本在后
