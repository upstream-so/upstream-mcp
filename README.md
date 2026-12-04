# Upstream.so — MCP Server

The official **Model Context Protocol** server for [Upstream.so][home], the cloud live-streaming platform. Point an AI assistant at one URL and it can run your channels: start and stop streams, reorder playback queues, search and add to your media library, run Live Studio scenes and graphics, plan schedules, and manage multistream destinations.

It is a **remote** server — nothing to install, no npm package, no local process. It mirrors the public [Upstream API][api] one-to-one, so every tool runs the same validation, ownership rules and rate limits as the REST endpoint behind it.

```
  ┌───────────────┐   MCP (Streamable HTTP)   ┌────────────────────┐
  │  your AI       │ ────────────────────────► │ studio.upstream.so │
  │  (Claude, ...) │ ◄──── tool results ────── │        /mcp        │
  └───────────────┘                            └─────────┬──────────┘
                                                         │ same code path
                                                         ▼
                                              ┌────────────────────┐
                                              │  Upstream API v1    │
                                              └────────────────────┘
```

## Endpoint

| | |
| --------- | ---------------------------------- |
| URL       | `https://studio.upstream.so/mcp`   |
| Transport | Streamable HTTP                    |
| Auth      | OAuth (recommended); API key fallback |

## Authentication

Connect with **OAuth** when your client supports it. Add the server URL, sign in directly on `studio.upstream.so`, and review the requested access. Your AI client receives an access token, never your Upstream password. Remove its access under **Profile → Connected apps**.

For clients with custom request headers, a **Personal Access Token** remains available under **Profile → API Keys**. Create a dedicated key for each client and store it in the client's secret settings. Existing API-key connections keep working.

Both methods grant access to the supported MCP tools for your account, including actions that change or delete data. OAuth's `mcp:use` scope is not a read-only mode. Enable your client's approval prompts and begin with a read-only request.

> The legacy `X-Upstream-Api-Key` header still works. New API-key connections should send `Authorization: Bearer`.

## Connecting

### ChatGPT

1. Enable **Developer mode** under **Settings → Security and login**, if your account and workspace allow it.
2. Open **Plugins**, select the plus button, and name the connection **Upstream**.
3. Enter `https://studio.upstream.so/mcp`. Choose OAuth authentication when prompted.
4. Sign in on Upstream, review the consent screen, and approve the connection.
5. Start a new conversation and select Upstream from the tools menu.

This uses a custom MCP connection. It does not require a published ChatGPT app. See [OpenAI's connection guide](https://developers.openai.com/plugins/deploy/connect-chatgpt) for current availability and settings.

### Claude

1. Open **Customize → Connectors** and select **+ → Add custom connector**.
2. Name it **Upstream** and enter `https://studio.upstream.so/mcp`.
3. Add the connector, select **Connect**, and sign in on Upstream to review and approve access.
4. Enable Upstream from the conversation's Connectors menu.

Custom connectors depend on your plan. Team and Enterprise owners must first add the connector for their organization. See [Claude's custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### Claude Code

```bash
claude mcp add --transport http --scope user upstream \
  https://studio.upstream.so/mcp
```

Open Claude Code, run `/mcp`, and select Upstream to authenticate. Sign in on Upstream and approve access, then run `/mcp` again to check the connection. See the [Claude Code MCP guide](https://code.claude.com/docs/en/mcp).

### VS Code

Run **MCP: Open User Configuration** from the Command Palette and add Upstream to `mcp.json`, keeping any other servers already configured:

```json
{
  "servers": {
    "upstream": {
      "type": "http",
      "url": "https://studio.upstream.so/mcp"
    }
  }
}
```

Start Upstream from the server configuration and follow the authentication prompt. Sign in on Upstream and approve access. VS Code discovers the OAuth settings automatically; no API key or client secret is needed. See the [VS Code MCP guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

### Kimi Code

Add Upstream to `~/.kimi-code/mcp.json`, keeping any other servers already configured:

```json
{
  "mcpServers": {
    "upstream": {
      "url": "https://studio.upstream.so/mcp"
    }
  }
}
```

Start a new Kimi Code session and run `/mcp-config login upstream`. Sign in on Upstream and approve access, then run `/mcp` to check the connection. You can also add the server interactively with `/mcp-config`. See the [Kimi Code MCP guide](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/mcp.html).

### Switching an existing connection to OAuth

Existing API-key connections keep working. To switch, remove the saved `Authorization` header or API-key setting from the Upstream server configuration, then reconnect and follow your client's sign-in steps above. A configured API-key header can prevent the client from starting OAuth.

### API-key alternative

Scripts and clients without OAuth can use a dedicated key from **Profile → API Keys**. Use the same endpoint and store this header in the client's secret settings:

```http
Authorization: Bearer YOUR_UPSTREAM_TOKEN
```

Replace the placeholder with your key only in those settings. Never paste a real key into a prompt, shared project configuration, support ticket, or directory submission.

Other clients need remote Streamable HTTP and OAuth or custom request headers. OAuth callback compatibility depends on the client.

Verify the connection with a read-only call: ask the assistant to list your streams.

## Tools

Tools use the same account ownership, validation, and rate limits as the public API.

### Streams

| Tool | What it does |
| ---- | ------------ |
| `list_streams` | List the streams owned by the account, newest first, paginated. |
| `get_stream` | Get one stream by UUID: settings, status, tags, destinations. |
| `create_stream` | Create a stopped draft (platform `none`), or a YouTube stream on a channel connected in Upstream Studio. It never takes a stream key. |
| `list_youtube_connections` | List the YouTube channels already connected in Upstream Studio. Pass one to `create_stream`. |
| `update_stream` | Partially update a stream; only provided fields change. |
| `delete_stream` | Permanently delete a stream and its configuration. |
| `start_stream` | Start broadcasting to the stream's platform. |
| `stop_stream` | Stop a running stream. This interrupts a live broadcast for viewers. |
| `show_streams` | Open an interactive overview of your streams in clients that show app views, such as ChatGPT: status, pagination and links to the stream builder. Same data as `list_streams`. |

Scheduling is part of a stream rather than a separate tool: `create_stream` and `update_stream` both take a `schedule` object covering start and end times, repeats, and continuous mode with its own run and break durations.

### Playback queues

Each stream owns queues by type: `video`, `audio`, `audio-secondary`, `external-videos`.

| Tool | What it does |
| ---- | ------------ |
| `get_stream_queue` | Get the ordered items of one queue. |
| `add_to_stream_queue` | Append media UUIDs to a queue — or `{url, name}` objects for `external-videos`. |
| `remove_from_stream_queue` | Remove one item. The media file itself is not deleted. |
| `reorder_stream_queue` | Replace a queue's playback order with a full ordered list of ids. |
| `skip_stream_queue` | Skip to the next item on a running stream without restarting it. Follows the playback order, including shuffle. |
| `play_stream_queue_item` | Play an item already in a running stream's queue from the start, without restarting the stream. |
| `get_stream_now_playing` | Get what the stream's audio and video players are playing right now. |
| `list_stream_play_history` | List what played on a stream, newest first, paginated. Play history is available on request through support. |
| `list_stream_ad_breaks` | List the ad-break requests a stream received, newest first, with the outcome of each. |

`skip_stream_queue` and `play_stream_queue_item` change live output. Their `202` reply confirms the request, not the playback.

### Media library

| Tool | What it does |
| ---- | ------------ |
| `list_media` | List and search the library, paginated. Filter by type, name or folder. |
| `get_media` | Get one file, including its processing state. |
| `update_media` | Update name and audio tags (title, artist, album, year, genre). |
| `delete_media` | Permanently delete a file. It also disappears from any queue referencing it. |
| `import_media` | Add files to the library from files attached in a ChatGPT chat or from public `https` links. See [Adding files](#adding-files). |
| `get_media_import` | Check an import: `queued`, `processing`, `completed` (with `media_id`) or `failed` (with `error`). |

A newly added file is *processing* until `get_media` reports `is_processing: false`. It can only be queued after that.

### Folders

| Tool | What it does |
| ---- | ------------ |
| `list_folders` | List folders, optionally filtered by parent. |
| `get_folder` | Get one folder by UUID. |
| `create_folder` | Create a folder, optionally inside a parent. |
| `update_folder` | Rename a folder, or move it under another parent. |
| `delete_folder` | Delete a folder and its subfolders. Contained files move to the library root. |
| `move_files_to_folder` | Move up to 100 files into a folder, or back to the root. |

### Multistream destinations

| Tool | What it does |
| ---- | ------------ |
| `list_destinations` | List the extra platforms a stream is restreamed to. |
| `update_destination` | Partially update a destination. |
| `remove_destination` | Remove a destination from the stream. |

Add new destinations in Upstream Studio. No MCP tool asks for or returns a stream key.

### Live Studio

These tools control a stream's Live Studio show through the same Studio services as the web interface. Call `get_live_studio` first for the scene, source, graphic and participant ids the others take.

| Tool | What it does |
| ---- | ------------ |
| `get_live_studio` | List scenes, sources, graphic targets and groups, audio settings and live cues. Returns no credentials or media URLs. |
| `save_studio_scene` | Create or replace a scene. Edits to the current scene apply at once; other scenes wait for `take_studio_scene`. |
| `take_studio_scene` | Switch to a saved scene: its layout, sources, playlist mute or pause, and graphics. It does not start a broadcast. |
| `delete_studio_scene` | Remove a saved scene. The current scene can't be removed. |
| `update_studio_settings` | Change the layout, appearance and playlist audio levels. This can change live output at once. |
| `add_studio_source` | Add a ready library video or image to the Studio source tray. |
| `update_studio_source` | Mute, unmute, pause or resume a video source, or change a slide. |
| `remove_studio_source` | Remove a media source from the tray. The library file stays. |
| `update_studio_participant_microphone` | Set a guest's mic volume (0 to 200 percent), echo cancellation, noise reduction and automatic gain. |
| `add_studio_graphics` | Add graphics, optionally as a multi-layer group. |
| `adopt_studio_graphic` | Make a saved Designer graphic or group triggerable in Live Studio. |
| `update_studio_graphics` | Edit a graphic's content, style, video mute and volume, or a group's name. |
| `cue_studio_graphic` | Show or hide a graphic, or a whole group at once. Needs an active browser-rendered stream. |
| `remove_studio_graphic` | Permanently remove a saved graphic and its group memberships. Library files stay. |

Guest invites, encoder inputs and their credentials stay in Upstream Studio.

### Tags and account

| Tool | What it does |
| ---- | ------------ |
| `list_tags` | List the account's tags. |
| `create_tag` | Create a tag. Names are unique per account. |
| `update_tag` | Update a tag's name, colour or icon. |
| `delete_tag` | Delete a tag. Streams keep working; they just lose it. |
| `get_account` | Get the authenticated account: id, name, email, plan and limits. |

## Adding files

MCP carries JSON, not file bytes, so Upstream fetches the files itself. Call `import_media` with either:

- **Files attached in ChatGPT.** ChatGPT passes the files attached in the chat to the tool. Attach the file and ask to add it to your library.
- **Public `https` links**, in any client: direct file links, or Dropbox, Google Drive and OneDrive share links. Other clients do not pass chat attachments this way, so share a public link there.

Send up to 20 files and links per call, one call at a time. Pass `folder_id` to import into a folder you own. `import_media` returns one `import_id` per file: poll `get_media_import` until `status` is `completed`, then poll `get_media` with its `media_id` until `is_processing` is `false` before you queue the file.

If a call returns `import_unconfirmed`, the files may still be queued: wait a few minutes and look for them with `list_media` before you import them again.

No tool asks you for an upload token or signed URL, and none returns one. ChatGPT fills in a signed `download_url` for each attached file; Upstream fetches the file with it and never repeats it. Results never repeat your links either.

The same flow is in the REST API: `import_media` mirrors `POST /api/v1/media/imports`, and `get_media_import` mirrors `GET /api/v1/media/imports/{id}`. Scripts that upload file bytes themselves can use the REST API's resumable TUS upload (`POST /api/v1/media/uploads`), which is not available through MCP. [upstream-upload-examples][examples] has runnable examples of that REST flow in Node, Python, Go and cURL.

## Rate limits and errors

Tool calls share the REST API's budget of **60 requests/minute** per account. On HTTP 429, back off.

Resources belong to the token's account only: a foreign id returns 403, an unknown id returns 404. Destructive tools carry MCP annotations, so clients that render confirmations will ask before deleting or stopping something.

## Reference

- [API documentation][api] · [OpenAPI spec][openapi] · [Postman collection][postman]
- [Model Context Protocol][mcp]
- [Connection setup](https://upstream.so/mcp/) · [Publishing and directory submissions](docs/publishing.md)

## About Upstream

Upstream runs live video in the cloud, without OBS or a machine of your own left switched on:

- [24/7 live streaming][247] — loop a library as a channel that never goes down
- [Pre-recorded live streaming][prerec] — schedule finished videos to go live
- [Live Studio][studio] — browser production with up to 10 guests
- [Multistreaming][multi] — one feed to YouTube, Twitch, Kick, TikTok and more

## Licence

MIT — see [LICENSE](LICENSE).

[home]: https://upstream.so/
[api]: https://studio.upstream.so/docs/api
[openapi]: https://studio.upstream.so/docs/api.openapi
[postman]: https://studio.upstream.so/docs/api.postman
[mcp]: https://modelcontextprotocol.io/
[examples]: https://github.com/upstream-so/upstream-upload-examples
[247]: https://upstream.so/24-7-live-streaming/
[prerec]: https://upstream.so/pre-recorded-live-streaming/
[studio]: https://upstream.so/live-studio/
[multi]: https://upstream.so/multistreaming/
