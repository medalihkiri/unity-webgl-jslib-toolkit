# Unity WebGL `.jslib` Toolkit

Drop-in browser integration plugins (`.jslib`) and matching C# MonoBehaviour wrappers extracted from [OfficeVerse](https://github.com/medalihkiri/officeverse-platform) to solve common **Unity WebGL** browser gaps.

> Companion plugin: see [`unity-photon-webgl-keepalive`](https://github.com/medalihkiri/unity-photon-webgl-keepalive) for keeping Photon PUN 2 connections alive in background browser tabs.

---

## Included Plugins & Wrappers

| Plugin (`Plugins/WebGL/`) | C# Wrapper (`Scripts/`) | Purpose |
|---|---|---|
| `FileUploader.jslib` | *(call via `[DllImport("__Internal")]`)* | Multi-file browser picker (`.pdf,.png,.jpg,.jpeg,.txt`) and `FormData` `fetch()` upload with Bearer auth & Unity callbacks |
| `GoogleAuth.jslib` | *(call via `[DllImport("__Internal")]`)* | Top-level OAuth redirect, query parameter extraction (`token`), and `history.replaceState` URL cleanup |
| `WebGLClipboard.jslib` | `TMPClipboardHandler.cs` | Captures `Ctrl+Z` (undo) and `Ctrl+A` (select all) for TextMeshPro fields in WebGL |
| `WebGLInputFieldPlugin.jslib` | `TMPWebGLInputFieldExtension.cs` | Floating HTML context menu (Copy / Paste) positioned over WebGL TMP input fields + clipboard hooks |
| `internetstatus.jslib` | `InternetStatusDisplay.cs` | Instant `navigator.onLine` check + `online`/`offline` DOM events bridged to Unity, with optional HTTP 204 ping verification |
| `ButtonHoverPlugin.jslib` | `ButtonHoverEffect.cs`, `InputFieldHoverEffect.cs` | Switches WebGL `<canvas>` CSS cursor to `pointer` on UI hover and resets on `mouseleave` |

---

## How to Use

1. Copy the `.jslib` files from `Plugins/WebGL/` into your Unity project's `Assets/Plugins/WebGL/` folder.
2. Copy any C# scripts you want from `Scripts/` into `Assets/Scripts/`.
3. Attach components cleanly to your UI objects:
   - **Connectivity indicator:** Attach `InternetStatusDisplay` to a GameObject and assign a `TextMeshProUGUI`.
   - **Cursor hover:** Attach `ButtonHoverEffect` to UI Buttons (also supports optional animated tooltips) or `InputFieldHoverEffect` to TMP input fields.
   - **TMP clipboard / undo / context menu:** Attach `TMPClipboardHandler` and/or `TMPWebGLInputFieldExtension` to a `TMP_InputField` GameObject.
   - **File upload / OAuth redirect:** Declare `[DllImport("__Internal")]` bindings in your manager script (`BrowserFileSelect`, `BrowserFileSubmit`, `BrowserFileClear`, `RedirectToURL`, `GetURLParameter`, `CleanURLParameters`).

### Note on WebGL Template Scope
`ButtonHoverPlugin.jslib` and `WebGLInputFieldPlugin.jslib` reference the global `unityInstance` variable exposed by Unity WebGL `index.html` templates (`window.unityInstance = unityInstance;`). Guard C# calls with `#if UNITY_WEBGL && !UNITY_EDITOR` when running inside the Unity Editor.
