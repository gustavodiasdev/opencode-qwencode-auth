# 🤖 Qwen Code OAuth Plugin for OpenCode

![npm version](https://img.shields.io/npm/v/opencode-qwencode-auth)
![License](https://img.shields.io/github/license/gustavodiasdev/opencode-qwencode-auth)
![GitHub stars](https://img.shields.io/github/stars/gustavodiasdev/opencode-qwencode-auth)

<p align="center">
  <img src="assets/screenshot.png" alt="OpenCode with Qwen Code" width="800">
</p>

**Authenticate OpenCode CLI with your qwen.ai account.** This plugin enables you to use the `coder-model` — powered by Qwen 3.6 Plus with video and vision support — through Qwen OAuth, without an API key.

> [!WARNING]
> **The Qwen OAuth free tier was discontinued on 2026-04-15.** Qwen Code's [authentication docs](https://github.com/QwenLM/qwen-code/blob/main/docs/users/configuration/auth.md) now describe Qwen OAuth as a sign-in for accounts with an active **Plus or Pro subscription** from [chat.qwen.ai](https://chat.qwen.ai). Without a subscription, authentication or requests made through this plugin are expected to fail. This plugin has not been re-verified against subscription accounts — if you have one, please report your results in the [issues](https://github.com/gustavodiasdev/opencode-qwencode-auth/issues). Otherwise, use an API key provider (Alibaba Cloud ModelStudio, OpenRouter, etc.) configured directly in OpenCode.

[🇧🇷 Leia em Português](./README.pt-BR.md) | [📜 Changelog](./CHANGELOG.md)

## ✨ Features

- 🔐 **OAuth Device Flow** - Secure browser-based authentication (RFC 8628)
- 🧠 **1M context window** - Massive context support for large projects
- 🔄 **Auto-refresh** - Tokens renewed automatically before expiration
- ⏱️ **Reliability** - Built-in request throttling and automatic retry for transient errors
- 🔗 **qwen-code compatible** - Reuses credentials from `~/.qwen/oauth_creds.json`

## 🚀 Installation

Edit `~/.config/opencode/opencode.json`:

```json
{
  "plugin": ["opencode-qwencode-auth"]
}
```

**That's it!** OpenCode will automatically install the plugin at startup.

### Alternative installation methods

#### From npm (explicit version)
```json
{
  "plugin": ["opencode-qwencode-auth@latest"]
}
```

#### From Git repository
```json
{
  "plugin": ["opencode-qwencode-auth@git+https://github.com/gustavodiasdev/opencode-qwencode-auth.git#main"]
}
```

#### Specific version
```json
{
  "plugin": ["opencode-qwencode-auth@1.5.0"]
}
```

## ⚠️ Limits & Quotas

The former free tier (1,000 requests/day, 60 requests/minute) no longer exists. Limits now depend on your Qwen subscription plan and are set by Qwen, not by this plugin.

> **Note:** For professional use, consider using a [DashScope API Key](https://dashscope.aliyun.com).

## 🔑 Usage

### 1. Login

Run the following command to start the OAuth flow:

```bash
opencode auth login
```

### 2. Select Provider

Choose **"Qwen Code"** from the provider list. If it is not listed, choose **"Other"** and type `qwen-code`.

> If OpenCode then asks for an **API key** instead of opening the browser, the plugin was not loaded — see [Troubleshooting](#-troubleshooting).

### 3. Authenticate

Select **"Qwen Code (qwen.ai OAuth)"**.

- A browser window will open for you to authorize.
- The plugin automatically detects when you complete authorization.
- **No need to copy/paste codes or press Enter!**

## 🎯 Available Models

### Coding Model

| Model | Context | Max Output | Features |
|-------|---------|------------|----------|
| `coder-model` | 1M tokens | Up to 64K tokens | Qwen 3.6 Plus — video & vision support |

> **Note:** This plugin aligns with the official `qwen-code` client. The `coder-model` alias maps to Qwen 3.6 Plus with hybrid reasoning, vision, and video input capabilities.

### Using the model

```bash
opencode --provider qwen-code --model coder-model
```

## 🔧 Troubleshooting

### OpenCode asks for an API key / "Qwen Code" provider is missing

This means OpenCode did not load the plugin. Versions up to 1.3.0 shipped TypeScript sources that recent OpenCode releases cannot load (`ENOENT ... src/constants.js`, `failed to load plugin`).

1.  Make sure the plugin is listed in `~/.config/opencode/opencode.json` (not the old `~/.opencode/opencode.jsonc`).
2.  Use version **1.5.0 or later**, which ships compiled JavaScript.
3.  Restart OpenCode so it reinstalls the plugin, and check its logs for `failed to load plugin`.

### "Invalid access token" or "Token expired"

The plugin usually handles refresh automatically. If you see this error immediately:

1.  **Re-authenticate:** Run `opencode auth login` again.
2.  **Clear cache:** Delete the credentials file and login again:
    ```bash
    rm ~/.qwen/oauth_creds.json
    opencode auth login
    ```

### Rate limit exceeded (429 errors)

The plugin retries 429 responses automatically with backoff. If they persist:
- Wait a few minutes before trying again
- Check the quota of your Qwen subscription plan
- Consider using a [DashScope API Key](https://dashscope.aliyun.com) for professional use with higher quotas

### Enable Debug Logs

If something isn't working, you can see detailed logs by setting the debug environment variable:

```bash
OPENCODE_QWEN_DEBUG=1 opencode
```

## 🛠️ Development

```bash
# Clone the repository
git clone https://github.com/gustavodiasdev/opencode-qwencode-auth.git
cd opencode-qwencode-auth

# Install dependencies
bun install

# Build the plugin (output in dist/)
bun run build

# Run unit tests
bun test
```

### Project Structure

```
src/
├── qwen/               # OAuth implementation
├── plugin/             # Token management & caching
├── utils/              # Retry, locking and logging utilities
├── constants.ts        # Models and endpoints
└── index.ts            # Plugin entry point
```

## 📄 License

MIT

---

<p align="center">
  Made with ❤️ for the OpenCode community
</p>
