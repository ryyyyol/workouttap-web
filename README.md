# WorkoutTap 网页版

WorkoutTap 是面向手机浏览器的力量训练记录工具。选动作，记重量、次数或时长，保存训练，再按日历、动作和肌群查看。训练记录同时用于计算肌群容量、身份和勋章。

这个独立版源自网页版 v60，只使用浏览器本地存储。没有账号、接口、数据库、Android 安装包或云同步。首次使用从空白开始，可按需要在设置中载入示例。

## 下载完整源码

从 [GitHub Release 下载可编辑的完整源码 ZIP](https://github.com/ryyyyol/workouttap-web/releases/download/web-v1.0.0/WorkoutTap-Web-MIT.zip)。Release 页面中 GitHub 自动生成的「Source code」不是这个完整发布包。

## 本地运行

需要 Python 3；跑测试另需 Node.js 22+。无需安装 npm 依赖。

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory public
```

打开 http://127.0.0.1:8000/ 。不要直接双击 HTML：浏览器可能拦截 `file://` 上的 ES 模块。自行托管时，部署 `public/`；支持站点子目录。

## 记录和备份

记录仅保存在当前浏览器与网址来源（协议、域名、端口）。换设备、浏览器、网址或清除站点数据前，请在「设置与说明 → 本地备份与迁移」导出 JSON。导入会先预览，再确认替换，不会和当前记录合并。备份是明文，不要提交到 GitHub 或贴到 Issue。不同标签页同时编辑没有自动合并保证。

## 开发与接手

先读 [AGENTS.md](AGENTS.md)，再看 [架构和交互流](ARCHITECTURE.md) 与 [回归清单](TESTING.md)。应用入口是 `public/account/workout/index.html`，目录中的 `account` 只是历史命名。代码是原生 HTML、CSS 与 ES 模块，不需要编译。执行 `npm test` 可运行 Node 测试。

## 授权

原创代码、文档使用 [MIT](LICENSE)。项目美术与第三方图片、音频不适用代码 MIT，见 [素材来源和许可](THIRD_PARTY_NOTICES.md)。动作示意仅供辨认，不代替教练、医生或器械使用说明。
