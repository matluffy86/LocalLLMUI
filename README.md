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

### 🚀 LocalLLMUI v1.0.3 — Navigation, Editor & Engine Improvements

This release focuses on smoother character navigation, better fullscreen text editing above the keyboard, smarter GGUF model memory handling, and screen wake-lock support during generation.

> **Developer Note on Vision (`mmproj`):** Vision Projector (`mmproj`) works! Still figuring out which GGUF vision models run flawlessly—when I tested sending the same image 5 times to a model to describe it, 2 out of 5 tries nailed the full picture, so feel free to experiment and see what works best on your device.

#### ✨ New Features
* **Stay Awake During Generation:** Added screen wake-lock while the AI is actively streaming a response so your display never dims or sleeps mid-generation.

#### 🎨 UI & Navigation Improvements
* **Character Navigation Flow Fix:** Fixed back navigation from Character chats so pressing the top back arrow or system back button returns directly to the Characters list and cleanly exits to the main chat screen without looping.
* **Expandable Prompt Box Upgrade:** Added proper vertical scrolling and IME keyboard padding to all fullscreen expanded prompt editors so bottom lines remain visible and editable above the keyboard.

#### ⚙️ Engine & Document Fixes
* **Smart GGUF Auto-Load:** Local GGUF models now stay connected in memory while the app is backgrounded, automatically unload when cleared from recent tasks, and auto-reload on the next app launch.
* **Document Reader Fix:** Fixed TXT, PDF, and JSON file attachments—the app can now properly read PDF and TXT files converted directly on Android.


---
<div align="center">
  
***Installation:***

</div>

1. Download the latest APK from the **[Releases](https://github.com/matluffy86/LocalLLMUI/releases/tag/v1.0.3)** page.
2. Verify the build on **[VirusTotal (0/65 Clean)](https://www.virustotal.com/gui/file/3c3497a1bff37a7ec92cfb0847516cd40e50bbe171ebc14e8f2bee47cc7e9cc0)** if desired.
3. Open the `.apk` on your Android device and allow installation from unknown sources.
4. Load a local `.gguf` model or configure your API URL inside **Settings**.


---
<div align="center">
  
***Support?***

</div>

<div align="center">

LocalLLMUI is completely free. If it improves your mobile AI workflow, feel free to support development on **[Buy Me a Coffee](https://buymeacoffee.com/matluffy86)**.

</div>






