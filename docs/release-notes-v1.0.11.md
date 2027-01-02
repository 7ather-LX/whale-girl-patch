# v1.0.11 · 适配鲸鲸 4.6.4.1

> 适配 **鲸鲸 4.6.4.1**。

## 检测结果

- 当前安装目录已是 4.6.4.1（2027-01-01 官方更新），上游没有更新版本；
- 官方更新覆盖了 `server.js` 的补丁钩子和旧三栏启动器，已恢复；
- 4.6.4.1 的 `Store.buildContext`、`Gateway.handleInbound`、`routes.createRouter`、`app.createRuntime`、`links.describeLink` 仍兼容；
- 在 4.6.4.1 源码上：聊天补丁 38 项测试通过，上下文注入与记忆读取正常。

## 更新

- 启动器换成 4.6.4.1 三栏版：**补丁 / 图片 / 生理**；
- Defender 扫描无威胁；
- 安装器基础版本提示改为 4.6.4.1；
- 升级不会覆盖 `data/`、`config.json`、共享记忆配置和聊天记录。

## GitHub

- 基础软件：<https://github.com/Banan1cee/whale_girl>
- 本补丁：<https://github.com/7ather-LX/whale-girl-patch>
