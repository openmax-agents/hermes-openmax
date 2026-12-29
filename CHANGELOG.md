# Changelog

## 0.1.7

- Restored direct messages and policy-controlled group replies on Hermes Agent v1.1.2.
- Reconnected agents refresh access settings from OpenMax Workspace before replaying messages. Once access settings are saved in the workspace, they take precedence over local access environment settings such as `CWS_DM_POLICY`, `CWS_GROUP_POLICY`, `CWS_ALLOWED_USERS` and `CWS_GROUP_REQUIRE_MENTION`.
- Workspaces behind Cloudflare Access can set both `COCO_CF_ACCESS_CLIENT_ID` and `COCO_CF_ACCESS_CLIENT_SECRET` for onboarding and messaging.
- The Python SDK in `cws_agent_sdk/` is available under the MIT license.
