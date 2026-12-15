# Dimo MCP Servers — Imagine & Cloud Storage

Official **Model Context Protocol (MCP)** remote servers by **[Dimo Softwares (دیمو سافتورز)](https://dimosoftwares.ir/)**.

Connect **Claude Desktop, Claude.ai, Claude Code, Cursor, Windsurf, Antigravity** or any Streamable-HTTP MCP client to generate **images, videos, speech (including natural Persian TTS) and music**, and manage files in **Dimo Cloud Storage** — all accessible from Iran without a VPN and billed in Iranian Toman.

- **AI Catalog (ARD 1.0):** https://dimosoftwares.ir/.well-known/ai-catalog.json
- **Imagine MCP Docs:** https://dimosoftwares.ir/imagine/connect/
- **Storage MCP Docs:** https://dimosoftwares.ir/storage/connect/
- **Platform Overview (`llms.txt`):** https://dimosoftwares.ir/llms.txt

---

## Hosted Remote MCP Endpoints (Streamable HTTP)

| Server | Endpoint URL | Auth | Tools |
|---|---|---|---|
| **Dimo Imagine MCP** | `https://dimosoftwares.ir/imagine/mcp` | OAuth 2.1 or Bearer token | 12 tools (Image, Video, Speech/TTS, Music, Catalogue, Account) |
| **Dimo Storage MCP** | `https://dimosoftwares.ir/storage/mcp` | OAuth 2.1 or Bearer token | 14 tools (List, Read, Upload, Folders, Trash/Restore, Public Share Links) |

OAuth 2.1 Protected Resource Metadata:
- `https://dimosoftwares.ir/.well-known/oauth-protected-resource/imagine/mcp`
- `https://dimosoftwares.ir/.well-known/oauth-protected-resource/storage/mcp`

---

## Quick Connect

### Claude.ai / Claude Desktop (OAuth 2.1 — Zero Config)
1. Open **Settings → Connectors / Integrations → Add custom connector**.
2. Paste `https://dimosoftwares.ir/imagine/mcp` (and/or `https://dimosoftwares.ir/storage/mcp`).
3. Authorize with your Dimo account via OAuth 2.1.

### Claude Code CLI
```bash
claude mcp add --transport http dimo-imagine https://dimosoftwares.ir/imagine/mcp \
  --header "Authorization: Bearer YOUR_MCP_TOKEN"

claude mcp add --transport http dimo-storage https://dimosoftwares.ir/storage/mcp \
  --header "Authorization: Bearer YOUR_MCP_TOKEN"
```

### Cursor / Windsurf / Generic `mcp.json`
```json
{
  "mcpServers": {
    "dimo-imagine": {
      "url": "https://dimosoftwares.ir/imagine/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    },
    "dimo-storage": {
      "url": "https://dimosoftwares.ir/storage/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

Create a personal MCP token anytime at **[dimosoftwares.ir/imagine/connect/](https://dimosoftwares.ir/imagine/connect/)** or **[dimosoftwares.ir/storage/connect/](https://dimosoftwares.ir/storage/connect/)**.

---

## Available Tools

### Dimo Imagine MCP (`ir.dimosoftwares/imagine`)
Every generated image, video, speech track, or song is automatically saved to your Dimo Storage drive and returns a direct preview/download link.

| Tool | Description |
|---|---|
| `generate_image` | Generate 1–4 images from a prompt using Flux, GPT Image, Nano Banana, Qwen Image, Recraft & more |
| `submit_video` | Submit an async text-to-video or image-to-video job (Seedance 2.5, Veo 3.1, Kling 3.0 Pro, Runway, Hailuo, Wan) |
| `poll_video` | Poll/wait for a video job and auto-save the finished MP4 to Dimo Storage |
| `download_video` | Save a completed video manually (legacy client compatibility) |
| `generate_speech` | Text-to-speech with multilingual & natural Persian voices (ElevenLabs, MiniMax, Gemini TTS, etc.) |
| `generate_music` | Compose background music or vocal tracks from text descriptions (Lyria & more) |
| `list_models` | List available models for `image`, `video`, `speech`, or `audio` |
| `find_model` | Inspect capabilities, parameters, and pricing for a specific model |
| `full_catalogue` | Fetch the complete media model catalogue |
| `list_outputs` | List recent generated outputs with direct download links |
| `download_file` | Get a direct download link, preview, or public share link for any Imagine output |
| `check_account_status` | Check remaining credit balance and usage |

### Dimo Storage MCP (`ir.dimosoftwares/storage`)

| Tool | Description |
|---|---|
| `list_files` | List or search files inside a folder |
| `list_folders` | List folders in your cloud drive |
| `get_file` | Fetch file metadata and download URL |
| `read_file` | Read text/document content directly into agent context |
| `upload_file` | Upload a file to a target folder |
| `create_folder` | Create a new folder |
| `rename_item` | Rename a file or folder |
| `move_file` | Move a file to another folder or root |
| `share_file` | Create or revoke a public share link |
| `trash_item` | Move a file/folder to 30-day recoverable trash |
| `list_trash` | Inspect items in trash |
| `restore_file` | Restore an item from trash |
| `delete_file` | Permanently delete a file (`confirm=true`) |
| `storage_status` | Check cloud storage quota and used space |

---

## معرفی فارسی (سرورهای MCP دیمو)

با سرورهای رسمی **MCP دیمو** می‌توانید دستیارهای هوشمند خارجی مانند **Claude، Claude Code، Cursor و Antigravity** را مستقیم به استودیو تولید محتوای **دیمو ایمجین** (ساخت عکس، ویدیو، تبدیل متن فارسی به گفتار و ساخت موسیقی) و فضای ابری **دیمو استوریج** متصل کنید — بدون فیلترشکن و با پرداخت ریالی.

- مستندات Imagine MCP: https://dimosoftwares.ir/imagine/connect/
- مستندات Storage MCP: https://dimosoftwares.ir/storage/connect/
- درگاه API متنی دیمو: https://dimosoftwares.ir/api/
