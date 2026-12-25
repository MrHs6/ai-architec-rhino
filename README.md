[Rhino 9 installation and compatibility beta](docs/RHINO9.md) · Windows installer includes separate Rhino 8 and Rhino 9 packages.

<p align="center"><img src="rhino-plugin/src/ArchiTec.Rhino/Assets/logo.png" width="72" alt="AI Archi-Tec logo"></p>
<h1 align="center">AI Archi-Tec for Rhino 8 &amp; 9</h1>
<p align="center">Architectural modeling. Your AI connection. Native Rhino geometry.</p>

![AI Archi-Tec product cover](docs/assets/product-cover.png)

<p align="center">
<a href="https://github.com/MrHs6/ai-architec-rhino/releases/tag/rhino-v0.6.2-beta.3"><b>Download for Windows</b></a> ·
<a href="docs/INSTALLATION.en.md">Installation tutorial</a> ·
<a href="docs/MCP-QUICKSTART.en.md">MCP setup</a> ·
<a href="docs/ARCHITECTURE.en.md">Architecture</a> ·
<a href="docs/README.fa.md">فارسی</a>
</p>

[![Windows build](https://github.com/MrHs6/ai-architec-rhino/actions/workflows/rhino-plugin.yml/badge.svg?branch=main)](https://github.com/MrHs6/ai-architec-rhino/actions/workflows/rhino-plugin.yml)
![Rhino](https://img.shields.io/badge/Rhino-8.31%2B-8970DD)
![Platform](https://img.shields.io/badge/Windows-x64-5474C9)
![Release](https://img.shields.io/badge/release-0.6.2--beta.3-C08D5E)
[![M8ven publisher verification](https://m8ven.ai/badge/mcp/mrhs6/ai-architec-rhino?variant=verified)](https://m8ven.ai/mcp/mrhs6/ai-architec-rhino?s=readme)

Open **`archtec`** inside Rhino to generate concept geometry, inspect your model or refine selected objects. Connect your own API account in the Rhino panel, or use Codex/Claude Desktop through local MCP. In API mode, review a viewport preview and click **Apply to Rhino**. In MCP mode, stay in your AI client: authorize native tool execution there and inspect the result without a local Apply step.

The standalone Archi-Tec Studio connects to Rhino through its separately distributed native bridge.

**Security notice.** Rhino plug-in version 0.6.2-beta.1 was withdrawn from GitHub after Microsoft Defender detected Expiro in its MCP bridge executable. If you ran that bridge, close Rhino and your desktop AI client and run a full Defender scan before installing 0.6.2-beta.3.

**Concept-modeling beta · Windows x64 · Licensed Rhino 8.31+ or Rhino 9 (compatibility beta) · Windows .NET runtime.** No shared API key or model credit is included. The ready-made installer needs no developer tools.

## Current Rhino prerelease — 0.6.2-beta.3

This replacement prerelease fixes a crash when closing a floating Archi-Tec panel. Use the matching Rhino distribution and verify its SHA-256 checksum against the [release assets](https://github.com/MrHs6/ai-architec-rhino/releases/tag/rhino-v0.6.2-beta.3). The historical verification reports below describe the builds tested at that time, not a new end-to-end test of beta.3.

**Persistent MCP conversations across hidden panels and idle time, with native model inspection and follow-up edits.** The latest installer includes independent provider profiles, authenticated OpenRouter discovery, explicit model selection and follow-up edits that retain their native object targets.

**MCP continuity:** connect once while Rhino is open. Hiding the panel or completing a request no longer stops MCP; idle sessions remain valid. Inspect the same native objects and page through large models. [Workflow, Stop behavior and verification](docs/MCP-CONTINUITY.md).

Connection controls and options scroll with the conversation while the multiline composer stays fixed. Generate, Analyze, Model Assist and the Grasshopper target use the same readable layout.

<p align="center"><img src="rhino-plugin/docs/api-controls-beta9.png" width="340" alt="Actual API controls with readable model names"><img src="rhino-plugin/docs/api-conversation-beta9.png" width="340" alt="Actual conversation after scrolling the upper controls away"></p>

## Editable Grasshopper definitions

**0.6.1-beta.1** already included editable native Grasshopper definitions through the same MCP bridge or Studio API conversation: discover components, create sliders and wires, refine the same graph and explicitly bake native Rhino geometry. API users select **Grasshopper · parametric definition**; MCP users stay in their AI client. Type `archtec` in Rhino to open the plug-in panel beside Grasshopper. There is no separate `.gha` installation.

**[Grasshopper setup and workflow →](docs/GRASSHOPPER.en.md)** · [راهنمای فارسی](docs/GRASSHOPPER.fa.md)

The same release installer supports both targets. Grasshopper authoring covers bounded built-in component libraries; arbitrary scripts, third-party add-ons and replacement of unrelated or reopened graphs are excluded. Installed MCP graph creation/editing/baking and the in-Rhino API graph path are verified; paid-provider Grasshopper graph generation remains unverified.

## Built with AI Archi-Tec: Azadi Tower

![Azadi Tower — normal Rhino rendered view of the final MCP-built model](rhino-plugin/docs/azadi-tower-render.png)

**Modeled in Rhino through AI Archi-Tec MCP, with Codex directing the native modeling tools.** This normal rendered viewport capture shows the final editable model: four flared stone piers, open crossing passages, a curved turquoise vault, stone lattice and crown details. The plugin executed and validated the operations; the conversation and follow-up edits stayed in Codex.

**339 valid closed native Breps · tower only · 45 m overall model height.** This is a photo-based architectural reconstruction with assumed fine dimensions. The image records the actual model delivered below.

**[Download the editable tower (.3dm)](https://github.com/MrHs6/ai-architec-rhino/releases/download/rhino-v0.6.0-beta.9/Azadi-Tower-Reference-Rebuild.3dm)** · [See the modeling workflow and checks](docs/AZADI-MCP-DEMO.en.md) · [View the full-size render](rhino-plugin/docs/azadi-tower-render.png)

## Three workspaces, distinct purposes

| Generate | Analyze | Model Assist |
|---|---|---|
| Create new concept geometry from a request. | Inspect actual dimensions, geometry health and layers. | Move, scale or extrude selected/recent geometry. |
| API facade/layer options; optional supported references. | Local read-only audits work without an API. | Explicit target scope, parameters and a new preview. |
| Preview → Apply → editable native objects. | Optional AI interpretation; no engineering simulation. | Preserve target identity where supported; native Undo. |

Each workspace keeps its own session draft, references and conversation. API profiles, MCP connection, preferences and About are separate pages.

## Design intent → native geometry

![Describe, validate, preview, Apply and refine](docs/assets/modeling-workflow.png)

The native catalog includes capped NURBS lofts, Brep booleans, sweeps, revolution, pipes, offsets, closed manifold meshes, arbitrary-vector extrusion, validated native geometry payloads, transformations and layer operations, alongside concept buildings and construction curves. Generated buildings have separate slabs, columns and facade parts with role/floor metadata. Model-generated scripts are not executed.

## Install in a few steps

![Download, install, open Studio and choose your conversation route](docs/assets/installation-quickstart.png)

1. **[Download the Windows installer ZIP](https://github.com/MrHs6/ai-architec-rhino/releases/download/rhino-v0.6.2-beta.3/ai-architec-rhino-0.6.2-beta.3-windows-installer.zip)** from Releases.
2. **Extract All**. Keep `install.cmd` beside the included `.yak`.
3. Save your work, close **every Rhino window**, and run **install.cmd** for Rhino 8 or **install-rhino9.cmd** for Rhino 9.
4. Reopen Rhino, type **`archtec`**, and press Enter.
5. Choose API chat in Rhino or a desktop MCP client, then create and inspect your first model.

**[Follow the full illustrated installation tutorial →](docs/INSTALLATION.en.md)**

Includes expected results for each step, API/MCP onboarding, first model, checksum verification, custom paths, updates, uninstall and troubleshooting. [راهنمای نصب فارسی](docs/INSTALLATION.fa.md)

The automatically generated **Source code** archives are for developers. Install the versioned Windows ZIP or Yak package. [Release assets and SHA256](https://github.com/MrHs6/ai-architec-rhino/releases/tag/rhino-v0.6.2-beta.3)

## Choose where you chat

| API · Chat in Rhino | MCP · Chat in your AI client |
|---|---|
| Open API profiles, choose a provider, enter your own key and load models. | Open MCP connection, choose Codex/Claude Desktop and click Connect. |
| Select a model, then describe your request in the Rhino panel. | Registration is automatic; first setup/upgrade may need one client refresh. |
| Independent endpoint, key, model and persistence per profile. | Client controls execution and inspection; local chat and Apply controls are hidden. |
| OpenAI, OpenRouter, Gemini, Anthropic, xAI/Grok and compatible/local adapters. | Keep the client open: subsequent Rhino MCP off/on reconnects automatically. |

Both routes use native geometry validation and Undo. API uses local preview/Apply; MCP uses client-authorized execution and receipts. Optional MCP previews are applied/cancelled from the client. Opening browser ChatGPT does not register the local bridge. Browser connectors/tunnels require separate setup; this release does not provision them.

![API and desktop MCP connection architecture](docs/assets/connection-architecture.png)

**[Technical architecture →](docs/ARCHITECTURE.en.md)** · [MCP setup and recovery](docs/MCP-QUICKSTART.en.md) · [Provider protocols and reference support](docs/PROVIDERS.md) · [Data and credentials](rhino-plugin/PRIVACY.md)

## Earlier interface captures

<table>
<tr>
<td width="50%" align="center"><b>Desktop MCP execution workspace</b></td>
<td width="50%" align="center"><b>Local model analysis</b></td>
</tr>
<tr>
<td align="center"><img src="rhino-plugin/docs/mcp-workspace-042.png" width="440" alt="Real 0.4.2 MCP workspace with a Codex proposal awaiting Apply"></td>
<td align="center"><img src="rhino-plugin/docs/analyze-workspace.png" width="440" alt="Real local Analyze workspace, captured in the preceding interface revision"></td>
</tr>
</table>

Real native UI captures. The interface captures below record the preceding 0.4.2 preview/Apply workflow; the 0.5 MCP route is client controlled. They are workflow evidence, not photorealistic renderings.

<details>
<summary><b>Explore the editable five-floor offline example</b></summary>

![Five-floor native concept geometry](rhino-plugin/docs/building-output.png)

This deterministic offline example produces 46 native parts for a 15 × 20 meter concept with five floors and 3.2 meter floor heights. It demonstrates native geometry and organization, not unrestricted AI design quality.

[Download the editable 3DM](https://github.com/MrHs6/ai-architec-rhino/releases/download/rhino-v0.4.1-beta.2/demo-building.3dm) · [Example plan](rhino-plugin/docs/building-plan.json)

</details>

## Verified behavior and beta scope

[M8ven publisher verification](https://m8ven.ai/mcp/mrhs6/ai-architec-rhino) confirms repository control. Its assessment currently has limited C# static-analysis coverage and has not inspected the MCP tool surface; it is not a complete security audit or a guarantee of safety.

**196 automated checks, 39 native layout checks and nine real OpenRouter workflow checkpoints pass.** Live acceptance with explicitly selected `openai/gpt-4.1-mini` covers Persian conversation, preview/Apply of a valid closed 2 × 4 × 3 meter solid, a follow-up move preserving its UUID, and 3DM save/reopen. Installed Grasshopper acceptance covers native graphs, explicit baking and separate Undo stacks. The earlier tower-only Azadi reconstruction contains 339 valid closed Breps. [Detailed evidence and actual test images](rhino-plugin/docs/VALIDATION.md)

Live accounts for other providers, vision quality, paid-provider Grasshopper graph generation, a real Claude MCP account and a second licensed workstation remain unverified. This evaluation beta does not provide BIM, construction documentation, photorealistic rendering, engineering simulation or exact reconstruction of arbitrary images. Food4Rhino distribution and the public Yak PackageManager catalog are separate services.

## Documentation and presentation assets

| Start here | Explore the implementation |
|---|---|
| [Step-by-step installation](docs/INSTALLATION.en.md) | [Architecture and tool contract](docs/ARCHITECTURE.en.md) |
| [MCP connection and recovery](docs/MCP-QUICKSTART.en.md) | [Provider protocols](docs/PROVIDERS.md) |
| [Persian guides](docs/README.fa.md) | [Build and distribution](rhino-plugin/docs/DISTRIBUTION.md) |
| [Editable diagrams and visual kit](docs/design/README.md) | [Validation](rhino-plugin/docs/VALIDATION.md) · [Release notes](rhino-plugin/docs/RELEASE-NOTES.md) |

## Build and contribute feedback

```powershell
git clone https://github.com/MrHs6/ai-architec-rhino.git
cd ai-architec-rhino\rhino-plugin
.\scripts\build.ps1 -UseNuGet
.\scripts\package.ps1
```

Source builds need Windows and .NET SDK 8; the pinned official RhinoCommon SDK is restored from NuGet. Running native UI/geometry acceptance needs licensed Rhino. [Report a reproducible issue](https://github.com/MrHs6/ai-architec-rhino/issues/new/choose) with versions and redacted errors.

Designed and owned by **Hasan Sharif Askari** · [ai-arch.ir](https://ai-arch.ir). Source is available for inspection; an open-source modification/redistribution license has not been granted. Beta binaries are available for public evaluation under [LICENSE.md](LICENSE.md).
