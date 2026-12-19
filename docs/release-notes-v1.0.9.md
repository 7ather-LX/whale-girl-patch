# v1.0.9 · 适配鲸鲸 4.3.1

> 适配 **鲸鲸 4.3.1**（仓库已迁移到 `whalegirl12/whale_girl`）。

## 检测结果

- 4.3.1 的 `Store.buildContext`、`Gateway.handleInbound`、`routes.createRouter`、`app.createRuntime`、`links.describeLink` 钩子仍兼容；
- 在 4.3.1 源码上跑了聊天补丁测试：**38 项全部通过**；
- 跨聊天指令、自然短语、群 ID 去重、链接阅读规则不变。

## 更新

- 启动器换成 4.3.1 三栏版：
  - **补丁 / 图片 / 生理**；
  - Defender 扫描无威胁。
- 安装器基础版本提示改为 4.3.1；
- README / NOTICE 中的基础软件仓库地址改为新仓库

  <https://github.com/whalegirl12/whale_girl>

## 安装

1. 先装鲸鲸 4.3.1；
2. 下载 ZIP 解压，双击 `install.cmd`；
3. 完全退出鲸鲸再打开；
4. 左侧「补丁」栏 / 私聊测试跨聊天指令。

`data/`、`config.json`、共享记忆配置和聊天记录不会被覆盖。
