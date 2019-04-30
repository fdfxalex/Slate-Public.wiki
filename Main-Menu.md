

# [File](#file-menu)

### New File
Create a new Slate File for editing. Will reset Slate to default settings.

### New From Folder
Create a new Slate File & Prompt to load Images from a folder in Windows Explorer.

### New From Image
Create a new Slate File & Prompt to load an image from Windows Explorer.

### New From Blank
Create a new Slate File & Prompt to generate a Layout. No Images will be loaded.

_This can be used for Shader-driven Flipbook generation_

### Validate Sequences
Check all Image Sequence objects currently used in the project, and prompt to save any unsaved images to disk for use.

### Export Tiles to JSON
_This feature requires active tiles in the current layout._

Will save the current flipbook layout as a JSON file, including File paths for each image. JSON key strings can be edited in Slate Settings.

### Reset Settings
Resets program settings without clearing the current project. This will reload the Slate default settings and will load your default Layout settings, but will not delete textures.

### Open Slate
Open a *.slt* format file, used by Slate to save the project.

### Open Recent .slt File
Slate stores a list of your recent projects and can re-open from this list.

### Save File
Save the current project to file. Will not export textures.

### Save As
Save the current project as a new file name (if already on disk)

***

_These features are considered legacy and will be removed in future versions_
### Install Filters from File [_legacy_]

### Reload All Textures [_legacy_]
***
# [Config](#config-menu)

### Save as Startup SLT
Stores the current session as the Startup file. Images and image sequences are *not* saved with this.
Slate will refer to this .slt file as the default settings.

### Reload default Slate File
Reloads the above .slt file

### Load Factory Settings
Loads the default, factory settings for Slate. Ignores any custom Default .slt files and reverts to the cooked in resource in Slate.

### Show SlateSettings.ini
Opens the folder where "SlateSettings.ini" can be found in Windows Explorer.

***

### Go to Folder
_This feature is contextual - if a folder is not found, a "SET" prefix will be applied, prompting the user to define the target folder._
On click, the corresponding folder will be opened in Windows Explorer.

### Filters
The folder where user-created filters (.sflt) are stored.
.sflt files are considered legacy and will be removed in a future update. For a replacement, please see the "Custom Shaders" section.

### Startup
The start up folder containing cached settings, UI layouts and UI Styles.

### User Shaders
The folder for Slate to look for Custom Shaders, on program initialization.

### User Presets 

***

# [Window](#window-menu)
### Reset UI
Reset the layout to the default.

### Window list
The window menu presents a list of all available windows to toggle visibility for. These are saved between sessions.


***

# [About](#about-menu)
### Show Info
Displays the necessary information for the current build.

### Show Splash Screen
Display the splash screen (which includes most-recent files, current build data, and start up tips.


***

# [Help](#help-menu)
### Check for Updates
Check with the server for update patches available.

Updates require an internet connection. 

If an update patch is found, Slate will automatically close and install the update. No installation or additional license updates are required.