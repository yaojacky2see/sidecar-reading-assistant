# Sidecar 阅读助手

[English](README.en.md)

Sidecar 是一个 Chrome 阅读侧栏，可以总结网页、翻译选段、围绕阅读材料追问，并把结果保存为 Markdown 笔记。微信读书支持自动读取当前屏与翻页后的内容，也可以把复制的段落带入侧栏，供你选择引用。

## 下载与安装

从 [GitHub Releases](https://github.com/yaojacky2see/sidecar-reading-assistant/releases/latest) 下载 Chrome 安装包或完整源码包。

1. 下载并解压完整源码包，在 Chrome 116 或更新版本中打开 `chrome://extensions`。
2. 打开「开发者模式」，点击「加载已解压的扩展程序」，选择解压后的 `02-运行/extension` 文件夹。
3. 打开一篇网页，点击工具栏中的 Sidecar 图标。打开侧栏设置，选择「直连」，填入自己的 API Key、接口基址和模型 ID。
4. 点击「总结」或在聊天框提问。生成后可点击「保存到 Obsidian」，选择本地笔记库。

如果下载的是独立扩展包 `-mit-chrome.zip`，第 2 步直接选择该包的解压目录。扩展需要用上面的方式在 Chrome 中手动加载。

## 模型接入

- **本地 Ollama**：启动 Ollama 并提前下载模型。在侧栏选「直连 → 本地 Ollama」，接口基址填 `http://localhost:11434/v1`，模型 ID 填已下载的模型名称。API Key 可留空。
- **第三方 API**：选「直连」并选择服务商预设，也可手动添加兼容接口。填写服务商提供的 API Key、接口基址和模型 ID。基址末尾无需再填 `/chat/completions`。

## 微信读书

打开书页并保留侧栏。读取和翻页识别会自动触发。网页正文可直接读取。需要对当前屏截图并识别时，请启动并配对 macOS 网关，模型仍可保持直连。

选中文字并点击微信读书的「复制」，或按 `⌘C` / `Ctrl+C`。识别到的片段会显示在侧栏。遇到网页复制已成功、侧栏没有显示片段的情况，在配对后可开启「微信读书复制后通过本机网关带入」。在侧栏点「引用这段」可将它用于下一条提问。复制标题或重点句后点击「总结」，Sidecar 会用它在来源页正文中定位相关段落。

## 文档

- macOS 网关安装、配对和排错见完整源码包中的 `docs/MACOS.md`。
- 隐私与权限见完整源码包中的 `02-运行/extension/PRIVACY.md`。
- [版本记录](CHANGELOG.md)

请通过 Issues 报告问题，并附上 Sidecar 版本、Chrome 版本、系统、复现步骤及脱敏后的错误文字。

## 许可证

本项目按 [MIT 许可证](LICENSE) 发布。
