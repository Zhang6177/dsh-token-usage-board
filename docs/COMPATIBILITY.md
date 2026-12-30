# 兼容性说明

| 组件 | 已验证环境 | 声明范围 |
| --- | --- | --- |
| DeepSeek Harness / dsh | `0.4.0-rc.2` | `engines.dsh` `^0.4.0-rc.2` |
| Node.js | 本地验证 `24.x` | `^24.22.3 || >=26.13.1`（与 DSH 一致） |
| Web UI | 官方 `web` Profile | 必需 |
| 主题 | 浅色、深色、跟随系统 | 支持 |
| 桌面封装 | 加载同源 Web UI 的封装 | 支持 |

DeepSeek Harness 仍处于开发者预览阶段，后续版本可能包含不兼容改动。本插件只依赖以下公开接口：

- Host：`sessionQuery`（`listSessions` / `readSession`，含 `inheritedEventCount`）、`session/event` 和 `webServer`；
- `webServer` 路由显式声明 `auth: 'anonymous'`：统计接口为只读（仅 GET/HEAD，
  POST 以 405 拒绝），服务器默认只绑定回环地址，且无头的 clean-profile 冒烟
  测试需要在没有浏览器 Peer 的情况下访问接口。DSH 0.2 起新路由默认
  `required`，会令这些请求返回 401，因此沿用 0.2 之前的匿名行为（官方
  `dsh-host-authentication-token` 的连接路由同样使用 `anonymous`）；
- Client：`sidebar.footer.action` 插槽（入口按钮），面板挂载到对话中栏
  （`[data-pane="conversation"]` / `[class*="centerCol"]`），与
  dsh-client-ui-task-board / cron-explorer 共用同一套「单占用中栏」互斥
  协议（`<html>` 上的激活属性 + `dsh-panel-activate` 自定义事件）；
- `@deepseek-ai/cordis` 声明为对等依赖；客户端所需的
  `dsh-client-locale`、`dsh-client-ui-renderer`、`dsh-client-ui-sidebar`
  等模块通过 `dsh.client.inject` 由 Profile 的浏览器模块表提供，不随包分发；
- React 19 由浏览器模块表提供（external），插件不携带 React 副本；
- 除上述中栏挂载点外，不查询、监听或修改 Harness 的 DOM 节点。

每次发布必须完成：

1. TypeScript 类型检查与单元测试；
2. 生产构建与 npm 包内容检查；
3. 在全新 `DSH_HOME` 中安装打包后的插件；
4. 合成配置并启动 Web Profile；
5. 检查统计接口返回结构；
6. 从 Profile 中移除插件，且不修改 Harness 官方包。

CI 覆盖 Node.js 24。扩大兼容范围前，应先对新的 Harness 预览版本进行验证。