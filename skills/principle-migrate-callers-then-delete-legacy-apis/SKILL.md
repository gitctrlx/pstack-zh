---
name: principle-migrate-callers-then-delete-legacy-apis
description: "引入新的内部 API、旧调用方还在时用。同一批改动里把调用方迁完、旧 API 删掉，不要留兼容层。"
disable-model-invocation: true
---

# Migrate Callers Then Delete Legacy APIs（先迁调用方，再删旧 API）

- 测试改成断言新契约；只护着重构前实现细节的测试，直接删掉

**适用条件：**
- 没有外部用户依赖向后兼容
- 项目扛得住一次协调好的破坏性变更
- 新 API 本身就是简化或重构的一部分
