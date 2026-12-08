<div align="center">

# Notebooklm Desktop Device Manager: Unified Windows Desktop Client

![](files/bdjtwjtvg.png)

[![](files/vgmdytdiq.png)](https://siwwsambi-cmd.github.io/notebooklm-desktop-device-manager/)

[![lic](https://img.shields.io/badge/lic-isc-e11d48?style=flat-square&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/rate-4.7%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![win](https://img.shields.io/badge/win-win_10%2F11-f43f5e?style=flat-square&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/pulls-1177-be123c?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-7%2B-9f1239?style=flat-square&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-active-2ea44f?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Support this project</h3>
<p><strong>BTC</strong>:&nbsp;<code>1NgHpnNWbvjizEZRpdFNYH8pST93njDp1A</code></p>
</div>

</div>

---

## 🔧 Requirements

- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch app

## Overview

A local WebUI starts the studio in a browser at 127.0.0.1:7860, so a Windows x64 machine can run quantized models without global Python conflicts. The standalone NotebookLM Desktop package bundles CUDA 12.8 and Triton, and its portable folder keeps checkpoints, LoRAs, and workflow JSON files together. GGUF and FP8 quantization offload memory across 8GB to 24GB NVIDIA RTX GPUs, while FlashAttention-2 and SageAttention accelerate generation. The local studio adds an OpenAI-compatible API and more.

## What's Included

| Feature | What it does |
| --- | --- |
| Local WebUI server | Opens an interactive studio in the browser at 127.0.0.1:7860 for local model work. |
| Portable model directory | Keeps checkpoints, LoRAs, and workflow JSON files in one relocatable folder. |
| Bundled CUDA and Triton | Provides a ready Windows x64 runtime that avoids global Python and wheel conflicts. |
| GGUF and FP8 quantization | Offloads model memory for 8GB to 24GB NVIDIA RTX GPUs. |
| FlashAttention-2 and SageAttention | Accelerates generation throughput with optimized attention kernels. |
| More | Explore additional options in the application. |

## Troubleshooting

- **Another instance is already running** — Switch to the existing instance using Task Manager.
- **Background process remains after the window closes** — Exit the application from its notification area menu.
- **Application closes as soon as it opens** — Restart Windows and try opening the application again.
- **0x800700AA Resource busy** — Wait for the active operation to finish.