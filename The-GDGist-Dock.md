# The GDGist Dock

|||
|---|---|
|<img width="286" height="331" alt="image" src="https://github.com/user-attachments/assets/87763ca7-4e80-43dc-90bf-f50464bd1beb" />|The GDGist Dock is the primary visual interface<br/>and structural hub for managing your project-local code snippets.<br/><br/>It seamlessly embeds into the Godot Editor's panel layout,<br/>completely replacing the need for external note-taking<br/>applications or floating text documents.|


## Core UI Elements

The dock is designed around a deeply optimized, drag-and-drop enabled tree control mechanism. 

* **The Tree Hierarchy:** Snippets are organized logically using standard folder structures. You can drag and drop items to reparent them instantly. Because GDGist mirrors this structure securely within the hidden `.gdgist` directory at your project root, your Godot FileSystem dock remains pristine.
* **Syntax-Highlighted Tooltips:** Hovering over any snippet in the tree instantly invokes a dynamic tooltip. This popup renders the snippet's raw code complete with GDScript syntax highlighting, allowing for rapid visual parsing of complex boilerplates without requiring you to open an edit dialog.

<img width="572" height="208" alt="image" src="https://github.com/user-attachments/assets/4cefec62-2cb9-4972-a336-84afd9d41d24" />

## Context Menu Operations

Right-clicking any element (or empty space) within the dock invokes the GDGist context menu. This menu provides complete structural control over your snippet definitions.

<img width="333" height="210" alt="image" src="https://github.com/user-attachments/assets/9e2b47dd-fee2-4bb2-a277-1260edfa8a5e" />

* **Create Folder:** Generates a new organizational directory within the currently selected scope. Use this to separate architectural patterns (e.g., `StateMachines`, `UI_Components`).
* **Create Gist:** Initializes a new, empty snippet definition inside the selected folder. Opens the snippet editor dialog where you can paste your boilerplate code and assign context rules.
* **Edit Item:** Opens the selected snippet or folder in the modification dialog, allowing you to update its name, contents, or contextual class bindings.
* **Duplicate:** Instantly clones the selected snippet. This is highly useful for creating slight variations of complex architectural boilerplates without retyping them.
* **Rename:** Triggers inline text editing for the selected item's label in the tree dock.
* **Delete:** Permanently removes the selected snippet or folder (and its contents) from the project-local `.gdgist` directory.