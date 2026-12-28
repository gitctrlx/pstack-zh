# 路由表示例

把这个文件复制到 `.cursor/automations/benny/` 之外，比如 `.cursor/benny/routing.md`，占位符全部换成真实值，再让 `routing.map_path` 指向这份副本。刷新插件包时不能覆盖它。

triage skill 只把这份文件当数据看。一条路由成立，靠的是报告或根因追踪里的证据，光关键词对上了不算。

```yaml
routes:
  - name: "billing-example"
    match:
      product_areas:
        - "billing-area-placeholder"
      code_paths:
        - "billing-code-path-placeholder"
      error_signatures:
        - "billing-error-placeholder"
    destination:
      slack_channel: "billing-channel-placeholder"
      tracker_team: "billing-team-placeholder"
    owners:
      - "billing-owner-placeholder"
    allow_feature_owner_ping: false

  - name: "desktop-example"
    match:
      product_areas:
        - "desktop-area-placeholder"
      code_paths:
        - "desktop-code-path-placeholder"
      error_signatures:
        - "desktop-error-placeholder"
    destination:
      slack_channel: "desktop-channel-placeholder"
      tracker_team: "desktop-team-placeholder"
    owners:
      - "desktop-owner-placeholder"
    allow_feature_owner_ping: false

fallback:
  destination: ""
  owners: []
  allow_feature_owner_ping: false

ping_policy:
  default: "off"
  allow:
    - "configured-feature-owner"
    - "confirmed-regression-author"
  deny:
    - "broad-on-call-group"
    - "unverified-owner"
```

## 规则

- `fallback.destination` 留空，除非真有一支团队愿意接所有没匹配上的报告。
- 产品区域、代码路径、错误特征都用稳定的标识。
- 公开的副本里不要放私人数据。
- 要发布的示例里，不要贴真实的用户 ID 或频道 ID。
- 功能负责人的 ping 先关着，等目标团队点头再开。
- 转路由只是告诉报告人该去哪儿，自动化绝不代为转发。
