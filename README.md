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
  
***Interface Preview For v0.1.2***

</div>

<div align="center">

| Chat Interface | Engine | New Sidebar |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/d6e88e8c-c29d-451e-9ffc-a12be1c00153" width="220" /> | <img src="https://github.com/user-attachments/assets/135bab7a-4374-406f-a530-afd68048ecea" width="220" /> | <img src="https://github.com/user-attachments/assets/aef207fe-5d10-46ea-998a-aa0966fd9359" width="220" /> |


</div>

<div align="center">

*(Note: Some features are tucked away behind long-press gestures—explore the header if you like hidden tools.)*

</div>

---

## ***Core Capabilities:***

* **Dual Backends:** Run local `.gguf` files offline via `llama.cpp` (with persistent model staging and a one-tap **Load** button), or connect to OpenAI-compatible endpoints like Ollama, LM Studio, KoboldCpp, vLLM, and OpenRouter.
* **Granular Sampling:** Stepped snap-tick sliders and manual inputs for Temperature, Min-P, Top-P, Top-K, DRY, XTC, Mirostat, and Repeat Penalty alongside built-in chat templates (ChatML, Llama 3, DeepSeek-R1, Gemma, Mistral, and more).
* **Workflow Tools:** Resume cut-off replies seamlessly with the **Continue (`>>`)** button, expand long prompt fields into a fullscreen editor, use `/` slash commands, attach multiple files with token counts, and listen via offline Android TTS.
* **Diagnostics & Local-First Privacy:** Built-in real-time **Logcat** viewer, live RAM/storage monitor with one-tap model unload, optional biometric lock, screen-capture shield, and full JSON backup/restore.

## ***What's New in v0.1.2:***

- **Local Vision Support (`mmproj.gguf`):** Load multimodal vision projectors directly alongside your local GGUF models.
- **Project Notebooks:** Organize dedicated study or project spaces in the sidebar with custom instructions and persistent reference notes.
- **Redesigned Workspace & Settings:** Cleaner Gemini-style sidebar with quick search toggle, session pinning, separated user/roleplay profiles, and a unified Settings hub.
- **Upgraded Attachments & Inline Editing:** New format picker for `.txt`, `.md`, `.pdf`, `.json`, and images, plus inline AI response editing and quick copy buttons.
- **Safer Storage & Context Engine:** Crash-safe atomic `.tmp` saves and automatic context-window budgeting to prevent KV-cache overflows on long chats.


---
<div align="center">
  
***Installation:***

</div>

1. Download the latest APK from the **[Releases](https://github.com/matluffy86/LocalLLMUI/releases/tag/v0.1.2)** page.
2. Verify the build on **[VirusTotal (0/66 Clean)](https://www.virustotal.com/gui/file/8e9da1d2bdc83c14b722140ee3504c8bf2b15b368c3656ca2e0d8e1de64c1934
)** if desired.
3. Open the `.apk` on your Android device and allow installation from unknown sources.
4. Load a local `.gguf` model or configure your API URL inside **Settings**.


---
<div align="center">
  
***Support?***

</div>

<div align="center">

LocalLLMUI is completely free. If it improves your mobile AI workflow, feel free to support development on **[Buy Me a Coffee](https://buymeacoffee.com/matluffy86)**.

</div>






