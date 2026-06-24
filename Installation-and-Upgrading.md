# Installation & Upgrading

Installing and updating GDGist follows standard Godot Engine deployment paradigms. The Community Edition is distributed via public channels, while the Pro Edition acts as a structural overlay.

## Installing the Community Edition

You can integrate the core GDGist engine into your project using any of the following methods:

**Method A: IDE Asset Store (Recommended)**
1. Open your project in the Godot Editor.
2. Navigate to the **Asset Store** workspace tab.
3. Search for **GDGist**.
4. Download and install the package.

[SCREENSHOT: The Godot Editor AssetLib tab showing the GDGist search result | HIGHLIGHT: The "Download" and "Install" buttons in the plugin preview window]

**Method B: Web Asset Store**
Navigate to the official [Godot Web Asset Store](https://store.godotengine.org/), search for GDGist, download the archive, and extract it into your project's root directory.

**Method C: GitHub Releases**
Download the [latest release](https://github.com/coldrockgames/god-gdgist-community/releases/latest) `.zip` directly from this GitHub repository. Extract the contents so the plugin resides precisely at `res://addons/coldrock-gdgist/`.

### Enabling the Plugin

Regardless of your chosen installation vector, you must explicitly enable the tool within the engine:
1. Go to **Project > Project Settings > Plugins**.
2. Locate **GDGist** in the list.
3. Check the **Enable** box. The GDGist dock will instantly initialize in your editor UI.

<img width="1202" height="229" alt="image" src="https://github.com/user-attachments/assets/bbc220ae-f9e2-4118-953f-db7b7753cdb7" />

---

## Upgrading to the Pro Edition

The premium [GDGist Pro Edition](https://coldrockgames.itch.io/gdgist) is distributed exclusively via itch.io. 

The upgrade process is a seamless, drop-in replacement. You do not need to uninstall the Community Edition, nor will you lose any existing project-local snippets during the process.

1. Download the Pro Edition `.zip` archive from [itch.io](https://coldrockgames.itch.io/gdgist).
2. Extract the downloaded archive directly into your Godot project's root folder (`res://`).
3. The archive is pre-configured with the exact `addons/coldrock-gdgist/` directory structure. Allow your operating system to merge the folders and overwrite the existing Community Edition files.
4. If Godot is currently open, toggle the plugin off and on via **Project Settings > Plugins**, or simply reload the project. The core architecture will automatically detect the Pro binaries and unlock the advanced feature set.

![upgrading](https://github.com/coldrockgames/god-gdgist-community/blob/38bce6a15344911c4103fef2ec8a32690510c673/assets/wiki/upgrading.gif)

> [!ATTENTION]
> After extracting the pro version into your project, make sure you click `Project -> Reload Current Project` to enable the Pro features!