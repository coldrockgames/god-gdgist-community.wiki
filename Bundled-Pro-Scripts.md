To demonstrate the capability of the in-memory execution environment, GDGist Pro Edition ships with production-ready Editor Scripts out of the box. These scripts solve highly specific, time-consuming workflow bottlenecks.

## 1. AI Prompter

Injecting complex class architectures into LLM context windows (ChatGPT, Claude, Gemini, etc.) requires tedious manual copying across multiple file tabs. The AI Prompter automates this entire data-gathering process.

**Workflow:**
1. Navigate to Godot's native **FileSystem** dock.
2. Multi-select all the files you wish to send to the AI.
3. Open the **AI Prompter** script in the GDGist execution window.
4. Press **Run Script**.

**Execution Logic:**
The script queries `get_editor_interface().get_resource_filesystem()` to identify your selection. It reads the raw text of every selected file and concatenates it into a single, beautifully formatted Markdown string. Each file is wrapped in its own code block with its relative path injected as a header. The final string is instantly pushed to your OS clipboard, ready to be pasted directly into your AI prompt.

## 2. Sprite Slicer

Game jams and asset pack integrations frequently involve monolithic SpriteSheet textures. While slicing these in Godot's `Sprite2D` region editor is possible, it severely limits your ability to reuse individual frames across UI elements, particles, or mesh materials.

The Sprite Slicer automates the generation of individual `AtlasTexture` resources.

**Workflow:**
1. Open the **Sprite Slicer** Editor Script.
2. At the top of the script, modify the configuration constants (e.g., `SHEET_PATH`, `GRID_X`, `GRID_Y`, `OUTPUT_DIR`).
3. Press **Run Script**.

**Execution Logic:**
The script loads the target texture, calculates the pixel math for the defined grid, and instantiates individual `AtlasTexture` resources for every cell. It then writes these to the disk as individual `.tres` files. 

**Architectural Advantage:** Because every generated `.tres` file points back to the *exact same* base texture memory ID, utilizing these sliced resources across your scene tree guarantees draw call batching on the GPU, maintaining optimal rendering performance.
