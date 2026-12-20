---
<div align="center">
  
***LocalLLMUI***

</div>

<div align="center">

A lightweight Android AI chat frontend for offline GGUF models and OpenAI-compatible APIs, built with Apple Liquid Glass aesthetics and deep sampler controls.

</div>

---
<div align="center">
  
***Project Note:***

 </div>
 
 <div align="center">

LocalLLMUI is distributed as a free, closed-source APK while I continue refining this solo build.

</div>

---
<div align="center">
  
***Interface Preview***

</div>

<div align="center">

| Chat Interface | Sampler Controls | Formatting & Templates |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/28758bce-44cd-4b18-abf1-c2c134dfa52b" width="220" /> | <img src="https://github.com/user-attachments/assets/7913fbcc-eb7e-49d5-abfa-9915d7cc0113" width="220" /> | <img src="https://github.com/user-attachments/assets/ed86df4d-65a2-4f53-978f-13b7af7c4f83" width="220" /> |

| In-App Logcat | Extra & Memory Monitor | Engine |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/004eedc5-d8a1-4503-8715-6eba737991c4" width="220" /> | <img src="https://github.com/user-attachments/assets/f2eb1fb7-f1a0-4688-9551-571387e3a822" width="220" /> | <img src="https://github.com/user-attachments/assets/71147852-6ac0-4ffb-b7ba-f6cdbe116940" width="220" /> |

</div>

<div align="center">

*(Note: Some features are tucked away behind long-press gestures—explore the header if you like hidden tools.)*

</div>

---
<div align="center">
  
***Why I Built This?***

</div>

<div align="center">

I am a solo AI enthusiast who wanted a mobile chat client that balances clean design with granular control. Most mobile apps force a choice between a modern layout or advanced parameters. LocalLLMUI combines a distraction-free frosted glass UI with full sampler tuning, local inference, and custom endpoint support.

</div>

---

***Core Capabilities:***

* **Dual Backends:** Run local `.gguf` files offline via `llama.cpp` (with persistent model staging and a one-tap **Load** button), or connect to OpenAI-compatible endpoints like Ollama, LM Studio, KoboldCpp, vLLM, and OpenRouter.
* **Granular Sampling:** Stepped snap-tick sliders and manual inputs for Temperature, Min-P, Top-P, Top-K, DRY, XTC, Mirostat, and Repeat Penalty alongside built-in chat templates (ChatML, Llama 3, DeepSeek-R1, Gemma, Mistral, and more).
* **Workflow Tools:** Resume cut-off replies seamlessly with the **Continue (`>>`)** button, expand long prompt fields into a fullscreen editor, use `/` slash commands, attach multiple files with token counts, and listen via offline Android TTS.
* **Diagnostics & Local-First Privacy:** Built-in real-time **Logcat** viewer, live RAM/storage monitor with one-tap model unload, optional biometric lock, screen-capture shield, and full JSON backup/restore.

---
<div align="center">
  
***Installation:***

</div>

1. Download the latest APK from the **[Releases](https://github.com/matluffy86/LocalLLMUI/releases/tag/v0.1.1)** page.
2. Verify the build on **[VirusTotal (0/66 Clean)](https://www.virustotal.com/gui/file/a6e748f9f315d8532dc1435d70c315e2994c855b2288da8684cb19665a36b714)** if desired.
3. Open the `.apk` on your Android device and allow installation from unknown sources.
4. Load a local `.gguf` model or configure your API URL inside **Settings**.

---
<div align="center">

***Testing & Feedback***

</div>

<div align="center">

This early release has primarily been tested on a **Samsung Galaxy S24 Ultra**. If you run into crashes, layout issues, or model-loading bugs on other devices, please open an **[Issue](https://github.com)** with your phone model and Android version.

</div>

---
<div align="center">
  
***Support?***

</div>

<div align="center">

LocalLLMUI is completely free. If it improves your mobile AI workflow, feel free to support development on **[Buy Me a Coffee](https://buymeacoffee.com/matluffy86)**.

</div>
