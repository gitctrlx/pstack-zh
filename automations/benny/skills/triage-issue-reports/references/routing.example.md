# 路由地图示例

把此文件复制到 `.cursor/automations/benny/` 之外，例如 `.cursor/benny/routing.md`，并替换每个占位符。让 `routing.map_path` 指向副本。包刷新不得覆盖它。

triage skill 把它当作数据。一条路由需要来自报告或原因追踪的证据。仅关键词匹配不够。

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

- 除非一个团队接受所有未匹配报告，否则让 `fallback.destination` 为空。
- 使用稳定的产品区域、代码路径和错误签名。
- 不要在公开副本中包括私人数据。
- 不要把原始用户或频道 ID 粘贴到将发布的示例中。
- 在目标团队同意之前，保持功能所有者 ping 关闭。
- 重新路由告诉报告者去哪里。自动化永远不交叉发布。
