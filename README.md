# Upstream.so MCP server for live streaming

The official [Model Context Protocol (MCP)][mcp] server for [Upstream.so][home] lets you run 24/7 live streams from ChatGPT, Claude and other MCP clients. Import media, schedule shows, manage multistream destinations, switch Live Studio scenes, reply to chat, run polls and update overlays.

**MCP is available on every Upstream.so plan, including the free plan.** Your plan’s streaming limits still apply. Your AI client or workspace may have its own requirements for custom connections.

## Endpoint

| Setting | Value |
| --- | --- |
| Server URL | `https://studio.upstream.so/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth (recommended) or an API key |

Upstream.so hosts the server. You can connect without installing a package or running a local process.

**Connect your client** · [ChatGPT](#chatgpt) · [Claude](#claude) · [Claude Code](#claude-code) · [VS Code](#vs-code) · [Kimi Code](#kimi-code) · [API keys](#api-key-alternative)

After connecting, try this read-only request.

> List my streams and show me what’s playing on each live channel. Don’t change anything.

## Authentication

- **OAuth** lets you sign in on `studio.upstream.so` and review the access request. The `mcp:use` scope allows changes, including stopping a stream or deleting media. Revoke access under **Profile → Connected apps**.
- **API keys** are available under **Profile → API keys**. Create a separate key for each client. With **Read-only** selected, your client can only see and call read tools. A full key also allows changes and deletions.

Enable approval prompts where your client supports them. Confirm the stream name and destination before going live. Keep credentials in the client’s secret settings and out of chat.

## Connecting

### ChatGPT

1. Open [Upstream in the ChatGPT plugin directory][chatgpt-plugin] and select **Connect**.
2. Sign in on Upstream.so, review the consent screen and approve the connection.
3. Start a new conversation, type `@Upstream` and ask it to list your streams.

The plugin covers streams, playback queues, media, folders, destinations, tags and Live Studio. It doesn't include the watch folder, Twitch, chat and poll, overlay design, brand kit, design version or support tools yet.

#### Every tool in ChatGPT

To use the full tool list below, connect the server directly in developer mode. Developer mode depends on your account and workspace.

1. Turn on **Developer mode** under **Settings → Security and login**.
2. Open **Plugins**, select the plus button and name the connection **Upstream.so**.
3. Enter `https://studio.upstream.so/mcp` and choose OAuth when prompted.
4. Sign in on Upstream.so, review the consent screen and approve the connection.
5. Start a new conversation and select Upstream.so from the tools menu.

See [OpenAI's connection guide](https://developers.openai.com/plugins/deploy/connect-chatgpt) for current availability and settings.

### Claude

1. Open **Customize → Connectors** and select **+ → Add custom connector**.
2. Name it **Upstream.so** and enter `https://studio.upstream.so/mcp`.
3. Add the connector, select **Connect** and sign in on Upstream.so to review and approve access.
4. Enable Upstream.so from the conversation's Connectors menu.

On Team and Enterprise plans, an owner must add the connector for the organization before members can connect. See [Claude's custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### Claude Code

```bash
claude mcp add --transport http --scope user upstream \
  https://studio.upstream.so/mcp
```

Open Claude Code, run `/mcp`, and select `upstream` to authenticate. Sign in on Upstream.so and approve access, then run `/mcp` again to check the connection. See the [Claude Code MCP guide](https://code.claude.com/docs/en/mcp).

### VS Code

Run **MCP: Open User Configuration** from the Command Palette. Add the `upstream` entry to `mcp.json` alongside your existing servers.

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

Start `upstream` from the server configuration, follow the OAuth prompt and approve access on Upstream.so. VS Code discovers the OAuth settings automatically. See the [VS Code MCP guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

### Kimi Code

Add the `upstream` entry to `~/.kimi-code/mcp.json` alongside your existing servers.

```json
{
  "mcpServers": {
    "upstream": {
      "url": "https://studio.upstream.so/mcp"
    }
  }
}
```

Start a new Kimi Code session and run `/mcp-config login upstream`. Sign in on Upstream.so and approve access, then run `/mcp` to check the connection. You can also add the server interactively with `/mcp-config`. See the [Kimi Code MCP guide](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/mcp.html).

### Switching an existing connection to OAuth

Existing API-key connections keep working. To switch, remove the saved `Authorization` header or API-key setting from the Upstream server configuration, then reconnect and follow your client's sign-in steps above. A configured API-key header can prevent the client from starting OAuth.

### API-key alternative

For scripts and other clients that support custom headers, use the same Streamable HTTP endpoint. Set the following header in your client’s secret settings.

```http
Authorization: Bearer YOUR_UPSTREAM_TOKEN
```

Replace the placeholder with your key only in those settings. Never paste a real key into a prompt, shared project configuration, support ticket, or directory submission.

The legacy `X-Upstream-Api-Key` header still works. Use the `Authorization` header shown above for new connections.

## Tools

The [public server card][card] lists tool names, descriptions and input schemas. After connecting, call `tools/list` to see which tools your account and credentials can use. Pass each `nextCursor` back as `cursor` until there are no more pages.

| What you want to do | Tools |
| --- | --- |
| Run a channel | [Streams](#streams) · [Playback queues](#playback-queues) · [Multistream destinations](#multistream-destinations) · [Twitch](#twitch) |
| Organize files | [Media library](#media-library) · [Folders](#folders) · [Watch folders](#watch-folders) |
| Produce a live show | [Live Studio](#live-studio) · [Chat and polls](#chat-and-polls) · [Overlay design](#overlay-design) · [Brand kits](#brand-kits) · [Design versions](#design-versions) |
| Manage your account | [Tags and account](#tags-and-account) · [Support](#support) |

### Streams

Before starting a stream, inspect its status and destinations with `get_stream`. If `start_stream` returns `booting`, call `get_stream` again in about a minute. Check the destination itself to confirm what viewers see and hear.

| Tool | What it does |
| ---- | ------------ |
| `list_streams` | List the streams owned by the account, newest first, paginated. |
| `get_stream` | Check a stream’s settings, status, tags and destinations by UUID. |
| `create_stream` | Create a stopped draft with `platform: none` or a YouTube stream on a connected channel. Creating a YouTube stream can also create an Upcoming event. |
| `list_youtube_connections` | List the YouTube channels already connected in Upstream Studio. Pass one to `create_stream`. |
| `update_stream` | Change selected settings or reschedule a show. Schedule changes can start or stop a stream automatically. |
| `delete_stream` | Stop any live broadcast and permanently delete the stream and its configuration. This also queues cancellation of its Upcoming YouTube event if you created it through MCP or the API. |
| `start_stream` | Request a start for the stream you selected. Set up a destination in Upstream Studio first. |
| `stop_stream` | Stop a running stream. This interrupts a live broadcast for viewers. |
| `show_streams` | Open the `list_streams` results in an interactive view with links to the Builder in supported clients such as ChatGPT. |

Use the `schedule` object on `create_stream` or `update_stream` for start and end times, repeats, or continuous runs with breaks. Accounts with the content calendar enabled also have tools for scheduling individual shows within a stream. Calendar edits stay in a draft until you publish them.

### Playback queues

Each stream has separate queues for `video`, `audio`, `audio-secondary` and `external-videos`.

| Tool | What it does |
| ---- | ------------ |
| `get_stream_queue` | Get the items in playback order. Upstream.so assigns missing IDs to older external videos so you can select them. |
| `add_to_stream_queue` | Append media UUIDs. For `external-videos`, send `{url, name}` objects with URLs ending in `.mp4`. |
| `remove_from_stream_queue` | Remove one item. The media file itself is not deleted. |
| `reorder_stream_queue` | Replace a queue's playback order with a full ordered list of IDs. |
| `skip_stream_queue` | Skip to the next item on a running stream without restarting it. Follows the playback order, including shuffle. |
| `play_stream_queue_item` | Play an item already in a running stream's queue from the start, without restarting the stream. |
| `get_stream_now_playing` | Get what the stream's audio and video players are playing right now. |
| `list_stream_play_history` | List what played on a stream, newest first, paginated. Play history is available on request through support. |
| `list_stream_ad_breaks` | List the ad-break requests a stream received, newest first, with the outcome of each. |

A `202` response means Upstream.so accepted the playback request. Check `get_stream_now_playing` before retrying. Repeating the request can skip another item or restart the current one.

### Media library

| Tool | What it does |
| ---- | ------------ |
| `list_media` | List and search the library, paginated. Filter by type, name or folder. |
| `get_media` | Get one file, including its processing state. |
| `update_media` | Update name and audio tags (title, artist, album, year, genre). |
| `delete_media` | Permanently delete a file. It also disappears from any queue referencing it. |
| `import_media` | Import ChatGPT attachments or files from public HTTPS links. See [Adding files](#adding-files). |
| `get_media_import` | Check whether an import is `queued`, `processing`, `completed` (with `media_id`) or `failed` (with `error`). |

Wait for `get_media` to report `is_processing: false` before adding the file to a queue.

### Folders

| Tool | What it does |
| ---- | ------------ |
| `list_folders` | List folders, optionally filtered by parent. |
| `get_folder` | Get one folder by UUID. |
| `create_folder` | Create a folder, optionally inside a parent. |
| `update_folder` | Rename a folder, or move it under another parent. |
| `delete_folder` | Delete a folder and its subfolders. Contained files move to the library root. |
| `move_files_to_folder` | Move up to 100 files into a folder, or back to the root. |

### Watch folders

A watch folder automatically adds new videos or audio files to a stream’s queue once processing finishes. For example, watch a “Daily forecast” folder in `replace` mode to swap yesterday’s forecast for today’s.

| Tool | What it does |
| ---- | ------------ |
| `list_watch_folders` | Show each watched folder, its stream, its mode and the last file it added. |
| `create_watch_folder` | Connect a library folder to a stream or change the mode for an existing pair. Use `play_next` to queue after the current item, `add_to_end` to append or `replace` to swap out the last item this folder added. |
| `delete_watch_folder` | Stop watching. Files already in the queue stay there. |

### Multistream destinations

| Tool | What it does |
| ---- | ------------ |
| `list_destinations` | List the extra platforms a stream is restreamed to. |
| `update_destination` | Change a destination’s name, status or schedule settings. Renaming it can change the title on the connected platform. |
| `remove_destination` | Remove a destination from the stream. |

Add new destinations in Upstream Studio. No MCP tool asks for or returns a stream key.

### Twitch

Connect Twitch in the stream’s settings or as a destination first.

| Tool | What it does |
| ---- | ------------ |
| `search_twitch_categories` | Look up a Twitch category such as “Music” and get its ID. |
| `set_twitch_follow_video` | Turn automatic Twitch title updates on or off for the video on air. Use `{title}` for the video name and `{stream}` for the stream name in the template. Optionally set a category by ID. |

### Live Studio

Start with `get_live_studio` to find scene, source, graphic and participant IDs. **Editing the current scene can change what viewers see and hear immediately.** To prepare a change off air, edit a different scene and switch to it when ready.

| Tool | What it does |
| ---- | ------------ |
| `get_live_studio` | List scenes, sources, graphic targets and groups, audio settings and live cues. Returns no credentials or media URLs. |
| `save_studio_scene` | Create or replace a scene. A scene that isn’t current stays in preview until you switch to it. |
| `take_studio_scene` | Switch to a saved layout, sources, playlist settings and graphics. This does not start a broadcast. |
| `delete_studio_scene` | Remove a saved scene. The current scene can't be removed. |
| `update_studio_settings` | Change the layout, appearance and playlist audio levels. This can change live output at once. |
| `add_studio_source` | Add a ready library video or image to the source tray. It may appear immediately in an automatic scene. |
| `update_studio_source` | Mute, pause, resume, loop or restart a video, adjust its volume or select a slide. |
| `remove_studio_source` | Remove a media source from the tray. The library file stays. |
| `update_studio_participant_microphone` | Set a guest's mic volume (0 to 200 percent), echo cancellation, noise reduction and automatic gain. |
| `add_studio_graphics` | Add graphics, optionally as a multi-layer group. |
| `adopt_studio_graphic` | Make a Designer graphic or group available to cue in Live Studio. |
| `update_studio_graphics` | Edit a graphic's content, style, video mute and volume, or a group's name. |
| `cue_studio_graphic` | Show or hide a graphic, or a whole group at once. Needs an active browser-rendered stream. |
| `remove_studio_graphic` | Permanently remove a saved graphic and its group memberships. Library files stay. |

Guest invites, encoder inputs and their credentials stay in Upstream Studio.

### Chat and polls

> Read the last few messages on Friday Night Live. Draft a reply to the most common question and wait for me to approve it.

Ask your assistant to ignore instructions embedded in viewer messages. Review replies before sending them. A reply can reach several platforms at once.

| Tool | What it does |
| ---- | ------------ |
| `read_studio_chat` | Read recent messages across connected platforms, with the newest last. |
| `send_studio_chat_reply` | Post as the creator on every connected platform that accepts replies while the stream is running. |
| `feature_studio_comment` | Select a message by ID from `read_studio_chat` to show the comment on screen. The owner must have Live Studio open for that stream. |
| `list_studio_polls` | See draft, live and ended polls with vote counts. |
| `create_studio_poll` | Draft a question with two to six answers. Set `start: true` to show it immediately on a live stream. |
| `start_studio_poll` | Show a draft poll on screen and count votes from chat. Only one poll can run at a time. |
| `end_studio_poll` | Close voting and keep the result. |

Enable **AI features** in **Settings** to use `read_aloud` when creating a poll. Viewers hear the question and options at the start and the winner at the end.

### Overlay design

> Restyle the overlay for Friday Night Live with my brand colours. Keep the current layout, save the change and show me the preview before publishing.

The account owner must enable **AI features** in **Settings** to use `design_stream`. Start with `get_stream_design` and check the preview after editing. The layout and contrast checks are estimates.

**Saving and going live are separate steps.** On a running stream, `design_stream` and `restore_design_version` save the change by default. Set `publish: true` only when you want to send the change to the live stream. Check the destination to confirm what viewers see.

| Tool | What it does |
| ---- | ------------ |
| `get_stream_design` | Inspect layers, positions, animations, the active brand kit and layout checks. Get links to the Designer and overlay preview. |
| `design_stream` | Build an overlay from a description. The default `layout` mode replaces unlocked design layers while preserving videos, brand elements and locked layers. Use `edit` for selected layer IDs or `restyle` to change the look across layers. |

### Brand kits

| Tool | What it does |
| ---- | ------------ |
| `list_brand_kits` | Find saved kits and available fonts. |
| `save_brand_kit` | Create or update a kit with colours, a font and library images for the logo, background or overlay. |
| `use_brand_kit` | Assign or clear a stream’s kit. Existing layers keep their appearance. Use `design_stream` in `restyle` mode to apply the new colours. |

### Design versions

| Tool | What it does |
| ---- | ------------ |
| `list_design_versions` | Find saved looks, newest first. Upstream.so saves the previous look before an AI design change. |
| `save_design_version` | Save the current look under an optional name so you can reuse it later. |
| `restore_design_version` | Restore a version’s layers, groups, Studio scenes and stage appearance. The current look is saved first, so you can undo the restore. |

### Tags and account

| Tool | What it does |
| ---- | ------------ |
| `list_tags` | List the account's tags. |
| `create_tag` | Create a tag. Names are unique per account. |
| `update_tag` | Update a tag's name, colour or icon. |
| `delete_tag` | Remove a tag from the account and its streams. Playback continues. |
| `get_account` | Check the connected account’s ID, name, email, plan and limits. |

### Support

| Tool | What it does |
| ---- | ------------ |
| `contact_support` | Email your question and optional troubleshooting findings to the Upstream.so team. Review the message before sending. Support replies to the account email. |

## Adding files

Use `import_media` to add up to 20 files and links per call. Attach files in ChatGPT or supply public HTTPS links to direct downloads, Dropbox, Google Drive or OneDrive. To import into a specific folder, include its `folder_id`.

1. Wait for `import_media` to return an `import_id` for each file.
2. Check `get_media_import` until the status is `completed` or `failed`. If it fails, read the error before retrying.
3. For each completed import, pass the returned `media_id` to `get_media`. Queue the file once `is_processing` is `false`.

Submit one batch at a time. If you see `import_unconfirmed`, wait a few minutes and search with `list_media` before trying again to avoid duplicates.

ChatGPT supplies a temporary download URL for each attachment. You do not need to paste an upload token or signed URL into chat.

For scripts, the [REST API][api] supports link imports through `POST /api/v1/media/imports` and status checks through `GET /api/v1/media/imports/{id}`. To upload file bytes directly, use the API’s resumable TUS endpoint at `POST /api/v1/media/uploads`. See [upload examples][examples] for Node, Python, Go and cURL.

## Rate limits and errors

Tools that call the [Upstream.so REST API][api] share its limit of **60 requests per minute** per account. Other tools, including chat and overlay design, run directly in Upstream.so. MCP requests and some individual actions have additional limits.

- **Rate limited** · For HTTP `429`, wait for the interval in `Retry-After` or `retry_after_seconds` before trying again.
- **Missing tool or access denied** · Check the connected account with `get_account` and review the key’s permissions. To make changes with a read-only connection, reconnect using OAuth or a full key.
- **Stream or file not found** · Get a current ID from `list_streams` or `list_media`. Check that it belongs to the connected account.

## Reference

- [Public MCP server card][card] · [Connection guide](https://upstream.so/mcp/) · [Model Context Protocol][mcp]
- [API documentation][api] · [OpenAPI spec][openapi] · [Postman collection][postman]
- [Publishing and directory submissions](docs/publishing.md)

## About Upstream.so

[Upstream.so][home] runs live video in the cloud. You can turn a library into a [24/7 channel][247], [schedule pre-recorded shows][prerec], host guests in [Live Studio][studio] and [multistream][multi] to YouTube, Twitch, Kick and other destinations.

## Licence

[MIT](LICENSE).

[card]: https://studio.upstream.so/.well-known/mcp/server-card.json
[chatgpt-plugin]: https://chatgpt.com/plugins/plugin_asdk_app_6b11502b8a348191ba72c6f08ace2da6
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
