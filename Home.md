![unnamed](https://github.com/user-attachments/assets/0811e37b-97c8-4097-9970-0c3d2a52b9bc)

Welcome to the Save in... Extension Wiki!

***

Save in... is a browser extension designed to enhance download management. It allows users to dynamically route downloads into pre-defined directories, rename files, and customize saving behaviors. This extension supports features like submenu creation and dynamic templates for renaming and routing.

Available on [Chrome Web Store](https://chrome.google.com/webstore/detail/save-in%E2%80%A6/jpblofcpgfjikaapfedldfeilmpgkedf) or on [Firefox Addons](https://addons.mozilla.org/en-US/firefox/addon/save-in).

***

## Version 4 (Manifest V3)

Save in 4.0.0 is a Manifest V3 extension on both Firefox 121+ and Chrome 121+ — see **[[Manifest V3]]** and **[[Firefox vs Chrome]]**. Highlights: a **History** tab, new variables (`:counter:`, `:uuid:`, `:mime:`/`:mimeext:`), a supported external/config API, and experimental **AI-agent tools** — see **[[Integrations]]**.

***


## Key Features

### Download Directories
- **Custom Paths**: Define relative paths for download locations.
- **Aliases and Comments**: Use aliases and comments for clarity in the menu.
- **Submenu Support**: Create hierarchical menu structures for organizing paths.

### Saving Options
- **Save Links**:
  - Save files directly from links.
  - **Prefer Links**: Prioritize saving links over other elements.
  - **Filter Support**: Use filters to refine which links are preferred.
- **Save Text Selection**: Save highlighted text directly.
- **Save Page**: Save the full webpage.
- **Save Tabstrip** (Firefox only): Save multiple open tabs simultaneously.
  - **Close Tab on Save**: Automatically close tabs after saving.
- **Open Dialogs**:
  - Trigger save dialogs based on conditions (e.g., missing file extension, save failure).
  - Use the Shift key for quick dialog access.

### Conflict Resolution
- **Duplicate Handling** (Chrome only):
  - **Uniquify**: Append a unique identifier to filenames.
  - **Overwrite**: Replace existing files.
  - **Prompt**: Ask for action when a conflict arises.

### Dynamic Downloads
- **Filename Routing**: Route files to specific folders based on patterns.
- **Renaming Templates**: Use templates to dynamically rename files.

***

## Integrations

Drive Save in from other extensions, scripts, or AI agents (WebMCP): see **[[Integrations]]**.
