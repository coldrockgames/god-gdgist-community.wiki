The true value of the GDGist Pro "Editor Scripts" feature lies in its ability to execute volatile, in-memory modifications to the active workspace. By directly interacting with Godot's `EditorInterface`, you can automate tedious scene setup and enforce project-wide structural standards without leaving a trace of tool scripts in your source control.

Below are architectural patterns demonstrating how to leverage Editor Scripts for daily development.

## 1. Recursive Scene Traversal

The most common requirement for editor automation is traversing the active scene tree to analyze or modify specific node types. Because Editor Scripts run in the active editor context, you can retrieve the scene root using `get_scene()`.

Here is a standard traversal boilerplate you should save as a Global Gist:

```gdscript
@tool
extends EditorScript

func _run() -> void:
	var root: Node = get_scene()
	if not root:
		push_error("No active scene open.")
		return
		
	_traverse_and_process(root)
	print("Batch processing complete.")

func _traverse_and_process(node: Node) -> void:
	# Insert your evaluation logic here
	if node is Sprite2D:
		# Example: Enforce Nearest filtering for pixel art projects
		node.texture_filter = CanvasItem.TEXTURE_FILTER_NEAREST
		
	for child in node.get_children():
		_traverse_and_process(child)
```


## 2. Selection-Based Refactoring
Often, you only want to operate on explicitly selected nodes rather than the entire scene tree. You can hook directly into the user's active selection via the EditorInterface.

```GDScript
@tool
extends EditorScript

func _run() -> void:
	var interface := get_editor_interface()
	var selection := interface.get_selection().get_selected_nodes()
	
	if selection.is_empty():
		push_warning("No nodes selected.")
		return
		
	for node in selection:
		# Example: Strip whitespace and strictly PascalCase node names
		var clean_name = node.name.replace(" ", "")
		node.name = clean_name
```

### Execution Strategy
Remember that _run() executes instantly. If you are performing destructive operations (like deleting nodes or overriding critical resource paths), ensure you utilize Godot's EditorUndoRedoManager within your script to maintain standard Ctrl+Z functionality for the user.


# Bundled Pro Scripts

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
