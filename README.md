# 可灵 AI for Orca（中国区 / China）

Official Orca plugin connecting Orca agents to **可灵 AI (Kling AI) China's hosted remote MCP server** (`https://klingai.com/mcp/plugin`) with OAuth 2.1 sign-in.

> For **Global (`kling.ai`)** accounts, see [`klingai-developer/kling-ai-orca-plugin`](https://github.com/klingai-developer/kling-ai-orca-plugin) (`https://orca.dev/plugins/klingai-developer/kling-ai-orca-plugin`).

## What this plugin adds

- **MCP Server (`kling-ai-cn`)**: Registers `https://klingai.com/mcp/plugin` (Streamable HTTP + OAuth 2.1 DCR + PKCE) under **Settings → MCP servers → From plugins**.
- **Capabilities**: 文生图/图生图、文生视频/图生视频（可灵 4.5 Preview / 4.0 / Flash、全能参考 Omni-Ref、动作控制、草稿升级成片）、可灵 Audio 1.0 音频生成与编辑、主体与音色管理及异步任务轮询。
- **No static API keys**: Each user signs in with their own China (`klingai.com`) account via OAuth 2.1.

## Install in Orca

- **From Orca Community Directory**: Settings → Plugins → Add marketplace → `https://github.com/stablyai/orca-community-plugins.git` (page: `https://orca.dev/plugins/klingai-developer/kling-ai-orca-plugin-cn`).
- **Direct Git URL**: Settings → Plugins → Install from Git → `https://github.com/klingai-developer/kling-ai-orca-plugin-cn.git`.

## Links

- 可灵官方 MCP 指南: https://klingai.com/app/mcp/guide
- 中国区插件仓库: https://github.com/klingai-tech/claude-plugin-cn
- 国际版 Orca 插件: https://github.com/klingai-developer/kling-ai-orca-plugin
