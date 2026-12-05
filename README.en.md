# Sidecar Reading Assistant

[简体中文](README.md) · [Download](https://github.com/yaojacky2see/sidecar-reading-assistant/releases/latest)

Sidecar is a Chrome sidebar for summarizing web pages, translating selections, asking follow-up questions, and saving Markdown notes to an Obsidian vault. The extension interface is currently in Chinese. The labels below match the buttons you will see.

## Install and connect a model

1. From [GitHub Releases](https://github.com/yaojacky2see/sidecar-reading-assistant/releases/latest), download and unzip the Chrome package ending in `-mit-chrome.zip`.
2. In Chrome 116 or later, open `chrome://extensions`. Turn on **Developer mode**, click **Load unpacked**, and select the extracted folder containing `manifest.json`. If you downloaded the full source package instead, select its `02-运行/extension` folder.
3. Open a web page, click the Sidecar toolbar icon, and open the sidebar settings. Choose **Direct connection (直连)** and enter your model provider’s API key, API base URL, and model ID.
4. Click **Summarize (总结)** or type a question in the chat box. To save the result, click **Save to Obsidian (保存到 Obsidian)** and choose your vault when prompted.

## Connect a local model or a hosted API

- **Local Ollama**. Start Ollama and download a model. In **Direct connection (直连)**, select **本地 Ollama**, use `http://localhost:11434/v1` as the API base URL, and enter the installed model ID. You can leave the API key empty.
- **Hosted API**. Choose a provider preset or add an OpenAI-compatible endpoint in **Direct connection (直连)**. Enter the provider’s API key, base URL, and model ID. Sidecar appends `/chat/completions` to the base URL.

## Read in WeRead

Open a book on WeRead and keep the sidebar open. Sidecar detects the reading page and attempts to refresh its context as you turn pages. Copy a word or passage from WeRead. When the excerpt appears in the sidebar, click **Quote this excerpt (引用这段)** to include it in your next question. If the quote is a heading or a key sentence, **Summarize (总结)** uses it to locate the relevant text on the source page.

If Sidecar needs to recognize text from a screenshot, use the macOS gateway. The gateway can also recover copied text when the browser-side copy detection misses it. Direct connection can still handle your model requests.

## Set up the macOS gateway

1. Download and extract the release attachment ending in `-mit-source.zip`. Install Node.js 22 or later and the Apple Command Line Tools. If needed, run `xcode-select --install` first.
2. From the extracted source folder, compile the macOS helpers and start the gateway. Keep the terminal open.

   ```bash
   bash "02-运行/setup-mac.sh"
   node "02-运行/bridge/server.mjs"
   ```

3. In another terminal in the same folder, run `cat "02-运行/bridge/state/pair-code"`. In Sidecar settings, keep the gateway address at `http://127.0.0.1:8799`, enter the six-digit code, and click **Pair / Reconnect (配对 / 重连)**.
4. To enable the optional clipboard fallback, check **微信读书复制后通过本机网关带入（需配对）**. With the WeRead tab in front and the sidebar open, copy the passage again. The excerpt stays available in the sidebar for you to choose whether to use it.

If a model request returns **401**, check your provider’s API key and base URL. If OCR or the clipboard fallback reports a **pairing error**, use the current code from the gateway. If the gateway cannot be reached, check that its terminal is still running.

The project is released under the [MIT License](LICENSE).
