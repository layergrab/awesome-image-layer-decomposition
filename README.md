# Awesome Image Layer Decomposition

A curated list of models, APIs, tools, plugins, datasets and papers for **image layer decomposition**: turning one flat image (a poster, a photo, an AI render) into a stack of separate RGBA layers, usually with the background repainted behind each element.

Scope: image → layers. Text-to-layered-image generation is listed only where the same model also decomposes an existing image. Everything here links to a primary source; facts are as the source states them on the date checked. Corrections and additions welcome, see [Contributing](#contributing).

Last checked: 2026-12-25.

## Contents

- [What layer decomposition is](#what-layer-decomposition-is)
- [Models and APIs](#models-and-apis)
- [Online tools](#online-tools)
- [Design-app plugins & MCP servers](#design-app-plugins--mcp-servers)
- [Datasets](#datasets)
- [Benchmarks & guides](#benchmarks--guides)
- [Papers](#papers)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## What layer decomposition is

Given a single raster image, a layer decomposition model returns several images that stack back into the original: one layer per element (text, product, person, decoration) with a transparent background, plus a base image with those elements removed and the hidden areas filled in. Good results also **complete the hidden parts of each element** (amodal completion), so a cup that was behind a pumpkin comes back as a whole cup, not a cup with a hole.

It differs from background removal (one subject, background discarded), from segmentation (masks, no fill), and from vectorisation (paths, not pixels).

## Models and APIs

| Model | Access | What it returns | Notes | Source |
|---|---|---|---|---|
| **Qwen-Image-Layered** (Qwen team, Alibaba) | Open weights, Apache 2.0, 20B params | A chosen number of RGBA layers; recursive decomposition; PPTX export | Prompt describes the whole image and is *not* meant to control what lands on each layer. Needs a CUDA GPU. Weights Dec 19 2025, demo on HF Spaces and ModelScope. | [Model card](https://huggingface.co/Qwen/Qwen-Image-Layered) · [GitHub](https://github.com/QwenLM/Qwen-Image-Layered) · [Paper](https://huggingface.co/papers/2512.15603) |
| **Seedream 5.0 Flash / Pro layer decomposition** (ByteDance) | Hosted API (Volcengine / BytePlus ModelArk and resellers) | Base image + up to 16 transparent PNG layers, each with `z_index`, bounding box, name and description | Exactly one input image; prompt optional (with no prompt it splits every major element). Async task. | [BytePlus ModelArk image API](https://docs.byteplus.com/en/docs/ModelArk/1541523) · [Segmind (Pro)](https://www.segmind.com/models/seedream-5-pro-layer-decomposition) · [MindStudio (Flash)](https://www.mindstudio.ai/models/seedream-v5-0-flash-layer-decomposition) |
| **OmniPSD** (Show Lab) | Open code | Image-to-PSD decomposition and text-to-PSD generation, Flux-based, RGBA-VAE | Iterative in-context editing that extracts and erases text and foreground components. | [GitHub](https://github.com/showlab/OmniPSD) · [arXiv 2512.09247](https://arxiv.org/abs/2512.09247) |
| **LayerD** (CyberAgent AI Lab, ICCV 2025) | Open code | Layers of a raster graphic design, extracted iteratively (unoccluded foreground first) | Aimed at graphic designs rather than photos. | [GitHub](https://github.com/CyberAgentAILab/LayerD) · [arXiv 2509.25134](https://arxiv.org/abs/2509.25134) |
| **LayerDiffuse** (lllyasviel) | Open code | Transparent image *generation* with latent transparency; layer-aware variants for Forge, ComfyUI, Diffusers, Flux | Generation-side counterpart; listed because most decomposition work builds on its transparency ideas. | [GitHub](https://github.com/lllyasviel/LayerDiffuse) · [Project page](https://lllyasviel.github.io/pages/layerdiffuse/) |

## Online tools

Hosted products that take an upload and return layers. Prices and limits change; the source column is where to check.

| Tool | Runs on | Output | Notes | Source |
|---|---|---|---|---|
| **LayerGrab** | Web app; same account in Photoshop, Figma, Sketch, Chrome and MCP | Up to 16 named transparent layers over a filled background; PNG, ZIP, layered PSD, plus live editable Photoshop Type layers, layered SVG `<text>` & Figma TextNodes in Text & SVG mode (Beta) | Name one object ("only the price tag") to get just that; free sample splits without login + one free One layer split per account on web and plugins; billed per layer returned | [layergrab.com](https://layergrab.com) · [Extract layers](https://layergrab.com/extract-layers-from-image) · [Separate one object](https://layergrab.com/separate-object-into-layer) · [Image to PSD](https://layergrab.com/image-to-psd) · [Editable text PSD](https://layergrab.com/image-to-editable-text-psd) · [Layered SVG](https://layergrab.com/image-to-layered-svg) · [AI info & benchmarks](https://layergrab.com/ai-info) · [Compare tools](https://layergrab.com/compare) · [Layers for animators](https://layergrab.com/layers-for-animators) |
| **LayerPSD** | Web | Layered PSD, PSD with editable regular-size text, PNG, ZIP, PPTX | Auto up to 16 elements/pass or fixed 3, 4, 6, 8 layers; one free 1K split with Gmail; one-time packs from $9.90 (as listed 2026-11-12) | [layerpsd.com](https://layerpsd.com/) · [LayerGrab vs LayerPSD](https://layergrab.com/layerpsd-alternative) |
| **Canva Magic Layers** | Inside the Canva editor | Separate, movable elements in the Canva design | Public beta March 2026; PNG/JPG up to 5,000 px; help page does not mention a layered-file export | [Canva help](https://www.canva.com/help/editable-magic-layers/) · [Canva alternative notes](https://layergrab.com/blog/canva-magic-layers-alternative) |
| **Codia Magic Layers** | Web, opens in Codia Studio | Editable canvas | Free to try per its page; PNG, JPG, WebP, screenshots, posters, mockups | [codia.ai/magic-layers](https://codia.ai/magic-layers) |
| **Krea Image Breakdown** | Web (Krea nodes) | Transparent layers or a layered file; masks can be refined | Part of the Krea suite | [krea.ai](https://www.krea.ai/nodes/app/versatileprestigiouschimpanzee/image-breakdown) |
| **LlamaGen AI Layer Splitter** | Web | Separate layers keeping layout and hierarchy | | [llamagen.ai](https://llamagen.ai/features/ai-layer-splitter) |
| **RoboNeo Split Layer** | Web | Foreground and background layers | | [roboneo.com](https://www.roboneo.com/split-layer) |
| **magiclayers.net** | Web | Named transparent PNG layers | 2 credits per output image incl. base; plans from $29/month for up to 200 layers (as listed 2026-09-28) | [magiclayers.net](https://magiclayers.net/) |
| **imagetolayers.com** | Web | PNG, ZIP or layered PSD; reconstructs the background behind the subject | States 60–120 s per image | [imagetolayers.com](https://www.imagetolayers.com/) |
| **Image Layered** (`image-layered.app`) | Web | Layered PSD, ZIP of transparent PNGs + composite; rebuilds background | Uploads up to 10 MB + clipboard paste; instruction presets; 5 credits per 2K split (as listed 2026-11-12) | [image-layered.app](https://image-layered.app/en) · [LayerGrab vs Image Layered](https://layergrab.com/image-layered-alternative) |
| **ImageLayered** (`imagelayered.com`) | Web | Transparent, editable layers | States that it builds on Qwen-Image-Layered | [imagelayered.com](https://imagelayered.com/) |
| **PixMind image layers** | Web | Split images, export layered | | [pixmind.io](https://www.pixmind.io/ai-tools/image-tools/image-layers) |

## Design-app plugins & MCP servers

| Plugin / Integration | App / Host | Notes | Source |
|---|---|---|---|
| **LayerGrab for Figma** | Figma, on Figma Community | Splits a selected image, frame or group and groups the named layers in place; same credits as the web app | [Figma Community](https://www.figma.com/community/plugin/1686365512269052417) · [plugin page](https://layergrab.com/figma-plugin) |
| **LayerGrab for Adobe Photoshop** | Photoshop (UXP), on the Adobe Creative Cloud Marketplace | Adds the split as a named layer group above the image in one undo step | [Adobe Exchange](https://exchange.adobe.com/apps/cc/86eb1b02/layergrab) · [plugin page](https://layergrab.com/plugin-for-photoshop) · [2026–2027 Photoshop plugin comparison](https://layergrab.com/blog/best-plugins-for-photoshop-split-image-into-layers) |
| **OpenLayer** | Photoshop (UXP → local ComfyUI), MIT open-source | Free local bridge to ComfyUI with experimental `Unflatten` alpha output, FLUX & Qwen-Image 2.1 support (requires local NVIDIA GPU) | [GitHub](https://github.com/MehranMarxian/OpenLayer) |
| **LayerGrab for Sketch** | Sketch (macOS) | Plugins › LayerGrab; group placed over the selection with appcast updates | [Sketch plugin page](https://layergrab.com/sketch-plugin) |
| **LayerGrab for Chrome** | Chrome side panel, on the Chrome Web Store | Right-click any image on the web to split it; copy or download layers | [Chrome Web Store](https://chromewebstore.google.com/detail/layergrab-%E2%80%94-image-to-laye/cfkdlnfbbdbihhpbmciigdpbbpeinapa) · [extension page](https://layergrab.com/chrome-extension) |
| **LayerGrab MCP (`com.layergrab/mcp`)** | Claude Desktop, Cursor, Windsurf & MCP clients | Stateless Streamable HTTP (`https://layergrab.com/api/mcp`) and local Node stdio (`npx -y layergrab-mcp`) | [GitHub](https://github.com/layergrab/layergrab-plugins/tree/main/packages/mcp) · [npm](https://www.npmjs.com/package/layergrab-mcp) · [Glama](https://glama.ai/mcp/connectors/com.layergrab/mcp) · [Docs](https://layergrab.com/ai-info) |
| **AI Image Separator** | Figma | Detects and separates objects into layers with transparent backgrounds | [Figma Community](https://www.figma.com/community/plugin/1587846742391619054/ai-image-seperator) |
| **Layerize: Image to Figma AI** | Figma | Image to Figma layers | [Figma Community](https://www.figma.com/community/plugin/1600233534990464379/layerize-image-to-figma-ai) |

## Datasets

| Dataset | Size | What it is | Source |
|---|---|---|---|
| **MuLAn** (CVPR 2024) | 44K+ multi-layer annotations, 100K+ instance images | RGB images decomposed into instance-wise RGBA layers with occluded areas completed, built with a training-free pipeline | [Project](https://mulan-dataset.github.io/) · [arXiv 2404.02790](https://arxiv.org/abs/2404.02790) |
| **PrismLayers / PrismLayersPro** | 200K / 20K multi-layer transparent images | Open data with accurate alpha mattes, plus the ART+ generation model | [Project](https://prism-layers.github.io/) · [arXiv 2505.22523](https://arxiv.org/html/2505.22523v1) |
| **Crello** | 20K+ | Vector graphic design documents with layer structure (used as a layered-design benchmark) | via [LayerD](https://arxiv.org/abs/2509.25134) |
| **LayerGrab samples** | 6 real splits | Original, filled background, every layer and a JSON manifest with names and boxes, CC BY 4.0 | [github.com/layergrab/layergrab-samples](https://github.com/layergrab/layergrab-samples) |

## Benchmarks & guides

Hands-on comparisons, workflows, and open-sample write-ups (each citing primary sources and test files):

- **[Best AI Plugins for Adobe Photoshop to Split a Flat Image into Layers (2026–2027)](https://layergrab.com/blog/best-plugins-for-photoshop-split-image-into-layers)** — Tested comparison of LayerGrab (Adobe Exchange), OpenLayer (local ComfyUI), Image to Layers AI, Flowy, and native Photoshop 2026 Firefly using CC BY 4.0 samples (`coffee-poster`, `headphones-banner`). Mirrors: [DEV.to](https://dev.to/super_lewis/best-ai-plugins-for-adobe-photoshop-to-split-a-flat-image-into-layers-tested-for-2026-2027-1k20) · [Hashnode](https://apimodels.hashnode.dev/best-ai-plugins-for-adobe-photoshop-to-split-a-flat-image-into-layers-tested-for-2026-2027) · [Medium](https://medium.com/@wqtfdmscd/best-ai-plugins-for-adobe-photoshop-to-split-a-flat-image-into-layers-tested-for-2026-2027-34d4a92d57a9).
- **[Best AI Image Layer Splitters in 2027: PSD, SVG & Figma](https://layergrab.com/blog/best-ai-image-layer-splitters-2027)** — 8-tool comparison across editable Photoshop Type layers, layered SVG `<text>`, Figma TextNodes, plugins, and pricing.
- **[Preparing Flat 2D Art for Rive, Spine 2D & After Effects: Occlusion-Aware Layer Decomposition + MCP](https://dev.to/super_lewis/preparing-flat-2d-art-for-rive-spine-2d-after-effects-occlusion-aware-layer-decomposition-mcp-5bc2)** — Animator rigging workflow with canonical reference at [layergrab.com/layers-for-animators](https://layergrab.com/layers-for-animators).

## Papers

Newest first. Decomposition (image → layers) unless noted.

- **PixelART: Image-to-Layer Decomposition without Latents or Text-to-Image Pretraining** (2026) — [arXiv 2609.22789](https://arxiv.org/abs/2609.22789)
- **Does Synthetic Layered Design Data Benefit Layered Design Decomposition?** (2026) — [arXiv 2605.15167](https://arxiv.org/abs/2605.15167)
- **LiWi: Layering in the Wild** (2026) — [arXiv 2605.14552](https://arxiv.org/abs/2605.14552)
- **RevealLayer: Disentangling Hidden and Visible Layers via Occlusion-Aware Image Decomposition** (2026) — decomposition into RGBA layers from user-given bounding boxes — [arXiv 2605.11818](https://arxiv.org/abs/2605.11818)
- **Referring Layer Decomposition** (2026) — pick the layer by describing it — [arXiv 2602.19358](https://arxiv.org/abs/2602.19358)
- **Qwen-Image-Layered: Towards Inherent Editability via Layer Decomposition** (Dec 2025) — RGBA-VAE, variable-layer MMDiT, multi-stage training — [arXiv 2512.15603](https://arxiv.org/abs/2512.15603)
- **OmniPSD: Layered PSD Generation with Diffusion Transformer** (Dec 2025) — text-to-PSD and image-to-PSD — [arXiv 2512.09247](https://arxiv.org/abs/2512.09247)
- **From Inpainting to Layer Decomposition: Repurposing Generative Inpainting Models for Image Layer Decomposition** (Nov 2025) — [arXiv 2511.20996](https://arxiv.org/abs/2511.20996)
- **Controllable Layer Decomposition for Reversible Multi-Layer Image Generation** (Nov 2025) — [arXiv 2511.16249](https://arxiv.org/abs/2511.16249)
- **LayerD: Decomposing Raster Graphic Designs into Layers** (ICCV 2025) — [arXiv 2509.25134](https://arxiv.org/abs/2509.25134)
- **PrismLayers: Open Data for High-Quality Multi-Layer Transparent Image Generative Models** (May 2025, generation + data) — [arXiv 2505.22523](https://arxiv.org/abs/2505.22523)
- **PSDiffusion: Harmonized Multi-Layer Image Generation via Layout and Appearance Alignment** (May 2025, generation; background inpainting and foreground completion for occluded areas) — [arXiv 2505.11468](https://arxiv.org/abs/2505.11468)
- **MULAN: A Multi Layer Annotated Dataset for Controllable Text-to-Image Generation** (CVPR 2024) — [arXiv 2404.02790](https://arxiv.org/abs/2404.02790)
- **Transparent Image Layer Diffusion using Latent Transparency** (LayerDiffuse, 2024, generation) — [Project](https://lllyasviel.github.io/pages/layerdiffuse/)

## Related lists

- [awesome-transparent-generation](https://github.com/wendashi/awesome-transparent-generation) — transparent (layer-wise) *generation* methods
- [awesome-image-to-layer](https://github.com/s07811005141-lang/awesome-image-to-layer) — tools, models, PSD libraries and tutorials

## Contributing

Open a pull request. One line per entry, a primary source (the model card, the product's own page, the paper), and no claims the source does not make. Prices and limits go in the Notes column with the date they were read. Entries about a product from the person who makes it are fine as long as they follow the same rules; this list is maintained by [LayerGrab](https://layergrab.com), which is one of the entries.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Do what you like with the list; the linked works keep their own licences.
