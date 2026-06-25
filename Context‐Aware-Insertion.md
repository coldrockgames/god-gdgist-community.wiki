The cornerstone of GDGist's workflow automation is its intelligent insertion engine. Rather than forcing you to sift through a static, global list of every snippet you've ever written, GDGist dynamically filters your library based on the active GDScript context.

This ensures that when you are writing a UI component extending `Control`, you aren't cluttered with 3D physics boilerplates meant for `RigidBody3D`.

## Invoking the Insertion Menu

To deploy a snippet directly into your active script, place your cursor at the desired insertion line and trigger the menu using one of two methods:

* **Keyboard Shortcut (Recommended):** Press `RAlt + .` (Right-Alt and Period). This is the fastest, keyboard-centric workflow.
* **Editor Context Menu:** Right-click anywhere within the Godot script editor and select **Insert Gist...** from the native context dropdown.

## The Contextual Hierarchy

When you trigger the insertion menu, the plugin's background parser instantly evaluates your current script's `extends` statement. It then walks up the GDScript inheritance tree and organizes the available snippets into a strictly tiered popup menu.

<img width="462" height="261" alt="image" src="https://github.com/user-attachments/assets/5c1938cf-137a-495f-ac8f-353d6ea6e6eb" />

The menu is strictly divided into the following hierarchical sections, from top to bottom:

### 1. Inheritance (Strict Context)
This section is populated first. It contains snippets that have their **Scope** explicitly defined to match the current class or any of its parent classes. 
* *Example:* If your script extends `CharacterBody3D`, this section will display snippets scoped to `CharacterBody3D`, `PhysicsBody3D`, `CollisionObject3D`, `Node3D`, `Node`, and `Object`. It guarantees immediate access to the most structurally relevant boilerplate.

### 2. Project (Unscoped / Local)
The second tier displays project-level snippets stored in your local `.gdgist` directory that lack a specific class scope. These are typically general-purpose utility blocks, generic singletons, or project-wide data structures that need to be accessible anywhere within the current repository, regardless of the active node type.

### 3. Global (Pro Edition Feature)
If you are running the GDGist Pro Edition, the final section displays snippets loaded directly from your OS user data directory. Like the Project tier, these are universally accessible, but they represent your cross-project architectural standards and foundational tools that persist across all your Godot workspaces.