---
name: principle-migrate-callers-then-delete-legacy-apis
description: "当引入新的内部 API 而旧调用者仍存在时应用。在同一波中迁移调用者并删除旧 API，而不是保留兼容层。"
disable-model-invocation: true
---

# Migrate Callers Then Delete Legacy APIs

- 更新测试以断言新契约，并删除只保护重构前实现细节的测试

**何时适用：**
- 没有外部用户依赖向后兼容
- 项目能吸收协调的破坏性变更
- 新 API 是简化或重构倡议的一部分
