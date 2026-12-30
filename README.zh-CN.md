# Peer Assist 朋友远程协助
<picture><source media="(prefers-color-scheme: dark)" srcset="zh-overview-dark.svg"><img src="zh-overview-light.svg" alt="一个短时授权会话连接电脑与浏览器"></picture>

[English](README.md) · [完整公开源码 ZIP](Peer-Assist-v0.2.0-public-source-release.zip) · [Windows 构建](../../actions) · MIT

Mac 与 Windows 的独立远程协助实验项目。朋友主动开启短时会话、逐项批准操作、随时结束。提供限定诊断、MCP 会话绑定与确认式浏览器页面交接。没有账号云端、任意命令、鼠标键盘远控、凭据读取、公网监听、无人值守功能。

## 源码
由于当前 Git 传输不可用，完整 44 个源码、双语文档、测试和构建脚本以公开 ZIP 形式发布。解压后按其中说明操作。
SHA-256：`8ad3ec765fd0201ea9f820f53745d1af5280d77961216cf2e354f63adbf5c865`

## 本机逐次批准
<picture><source media="(prefers-color-scheme: dark)" srcset="zh-consent-dark.svg"><img src="zh-consent-light.svg" alt="被协助者明确批准后执行并返回回执"></picture>

## 同会话浏览器交接
<picture><source media="(prefers-color-scheme: dark)" srcset="zh-browser-dark.svg"><img src="zh-browser-light.svg" alt="朋友在浏览器本地确认预设页面"></picture>

## 构建与验收
Apple Silicon Mac 独立程序已冻结编译及测试，但未公证。Windows x64 由 GitHub Actions 标准运行器构建；仅当源码测试、实际 Windows DPAPI、冻结 EXE 与 MCP 回环等验收通过后才上传构建产物。以实际 Actions 结果为准。真实浏览器插件和跨两台物理设备网络仍待验证。不要绕过系统安全保护。
