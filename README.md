# DevTools 官方插件市场 (DevTools-Plugins)

这里是 **DevTools（工具箱）** 官方插件市场索引仓库，托管插件索引 `registry.json` 与各平台预编译 `.dtplugin` 分发包（GitHub 与 Gitee 双端同步）。

## 市场索引地址

- **Gitee 国内镜像（客户端默认启用）**：
  `https://gitee.com/XiaoLangGittee/DevTools-Plugins/raw/main/registry.json`
- **GitHub 官方源（备用）**：
  `https://raw.githubusercontent.com/DuZunTianXia/DevTools-Plugins/main/registry.json`

## 如何使用

1. 打开 **DevTools 工具箱** → **插件中心** → **插件市场**。
2. 默认已内置并启用 **Gitee 国内镜像**（也可在「市场源」中切换启用 GitHub 源或添加自建市场）。
3. 刷新市场即可一键安装或更新插件；安装与更新过程会自动执行 `SHA-256` 校验与回滚式原子替换。

## 当前收录插件

| 插件 ID | 名称 | 版本 | 说明 | 平台 |
| :--- | :--- | :--- | :--- | :--- |
| `devtools.env-manager` | 软件环境管理 | `v2.2.0` | 本机语言运行时扫描、服务状态监测与控制、PATH 诊断及环境变量检查 | Windows x86_64 |
| `devtools.ports` | 端口检测与进程管理 | `v2.0.0` | 跨平台扫描本机 TCP 监听端口、终止冲突进程及联动 API 探测 | Windows x86_64 |
| `devtools.api-debug` | API 接口调试工作台 | `v2.0.0` | 原生无 CORS 限制 HTTP 请求调试、TCP 探活与跨插件联动 | Windows x86_64 |

## 开发者如何提交新插件 / 更新版本

1. 在本地完成插件开发（支持 **Rust / Go / Python / Node.js / C++ / Zig / Shell** 等任意语言后端及纯前端 UI 插件）。
2. 建议在 `plugin.json` 中填写 `repoUrl`（开源仓库地址）与 `homepage`（可选），方便用户与审核员直接访问源码。
3. 在 DevTools 工具箱「插件中心」点击你的插件卡片上的 **「申请发布」** 按钮：
   - 软件会自动打包 `.dtplugin` 并计算 `SHA-256`。
   - 填入 `.dtplugin` 的公网下载直链与更新日志。
   - **免 Token**：自动打开预填好的 Issue 页面（正文已复制到剪贴板），登录普通 GitHub / Gitee 账号点击提交即可。
   - **可选 Token**：填写个人普通 Token 也可直接通过 API 创建带 `plugin-submission` 标签的 Issue。
4. 仓库管理员会在软件内「审核队列」中下载并校验 `SHA-256`，审核通过后自动转存到 Release、更新 `registry.json` 并关闭原 Issue。

## 规范文档

- 插件开发规范：`DevTools/docs/PLUGIN_DEVELOPMENT_GUIDE.md`
- 市场索引与自建仓库规范：`DevTools/docs/PLUGIN_MARKET_SPEC.md`
- 主程序仓库：[GitHub](https://github.com/DuZunTianXia/DevTools) · [Gitee](https://gitee.com/XiaoLangGittee/DevTools)