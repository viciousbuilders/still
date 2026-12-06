# Uploading the verified recording to Loom

## Prefer an available official integration

Default endpoint: https://mcp.atlassian.com/v2/mcp (Atlassian MCP v2). Use the client's supported MCP configuration and OAuth sign-in flow. Grant Loom read/write access for the Atlassian site linked to the intended Loom workspace.

The official tool catalog names `createLoomObjectUpload` to obtain an upload recipe and `publishLoomObject` to finish publishing after the file bytes are transferred. `listLoomObjects` and `listLoomObjectFolders` support read-only discovery; `updateLoomObjectMetadata` and `updateLoomObjectVisibility` manage the result. Discover these tools and inspect current schemas before calling them. MCP v2 exposes some tools on demand, so an absent tool in the initial list does not alone prove it is unavailable.


Loom's documentation describes video upload, processing, publishing, and shareable URLs through Atlassian MCP's write capabilities. The workspace must be linked to an Atlassian Cloud site. These are documented capabilities, not proof that the current agent has an authenticated upload tool.

Discover the tools exposed in this session and inspect their schemas. For a CLI or other connector, inspect its documented commands and input contract instead; apply the same upload and verification requirements below. `write_loom` is a documented capability/toolset label: do not assume a callable function with that name or invent its upload arguments. A configured Atlassian connection may expose only Jira/Confluence tools or lack Loom write permissions.

When supported:

1. Resolve the intended workspace/folder and inspect access settings. Use existing session context; ask only if the destination cannot be resolved.
2. Supply the actual local media through the tool's documented file-transfer method. A local filesystem path is not automatically readable by a remote MCP server. If a signed upload URL is returned, follow its documented HTTP method and headers without exposing the URL or credentials in reports. Do not publish the video to a temporary public host to work around this.
3. Set a concrete feature title and a short description of what was verified, including material limitations. Use the requested visibility or the narrowest supported default.
4. Save the returned video/upload ID immediately. Follow the tool's documented processing/completion mechanism with bounded waiting. On a timeout, inspect that ID before retrying; do not blindly create duplicate uploads.
5. Verify processing completion, the title, and access setting. Check playback through the available supported surface when possible. If metadata is all that can be checked, say playback was not verified. Report a pending upload as pending, not complete.

A requested upload is already authorized. Authentication may still require the user to complete the provider's sign-in flow. Use the runtime's secure credential mechanism if a secret is needed; never store credentials in the skill, reports, scripts, or repository.

## Signed-in browser fallback

If no usable MCP, CLI, or other upload connector exists, use Loom's normal upload UI when permitted by the runtime. Use Aside when the user has it available; otherwise use an allowed browser alternative. Read the `aside-browser` skill and current `aside guide` instructions first. Inspect the live UI instead of hardcoding selectors. Select the target workspace, upload the local MP4 using the supported file chooser, and inspect the resulting video page, processing state, and sharing controls.

Loom's upload documentation currently lists Business, Business + AI, and Enterprise plans. If uploading is unavailable, preserve the local video and report the blocker. Do not buy a plan, change account configuration, or switch hosting providers implicitly.

If the tool cannot transfer a local file, preserve the artifact and report that limitation. Do not reverse-engineer private Loom endpoints or extract browser cookies as an upload workaround.

## Sources

Checked 2026-11-24; recheck when capabilities or authentication differ:
- Current tool catalog: https://support.atlassian.com/atlassian-ai-gateway/docs/supported-tools/
- Loom MCP capabilities: https://support.atlassian.com/loom/docs/loom-mcp-tools/
- Upload requirements: https://support.atlassian.com/loom/docs/upload-or-import-videos/
- Atlassian setup: https://support.atlassian.com/atlassian-rovo-mcp-server/docs/getting-started-with-the-atlassian-remote-mcp-server/

Related projects found during research: https://github.com/renuo/record-demo-agent-skill records local feature demos; https://browser-use.com/skills/loom documents reading and enumerating Loom recordings. Neither reviewed source supplies this complete acceptance-test, recording, and Loom-upload workflow. This skill is independently written and does not install those projects.
