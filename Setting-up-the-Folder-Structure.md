## Briefing

What is a folder structure? A folder structure is a series of folders that separate your project files into categories (Ex: Models, Scripts, Textures).

The Unity Project Organizer separates all assets into parent folders. Parent folders are located inside the assets folder.

Parent Folders:
- Animations
- Audio
- Materials
- Models
- Prefabs
- Resources
- Scenes
- Scripts
- Textures
- Shaders
- Fonts
- Physics
- Editor
- Settings
- Plugins
- Extensions
- Presets

Parent folders may also contain folders known as subfolders. These folders organize categories by type (Ex: Audio| Music, SFX).

## Warnings

The folder structuring tool is nondestructive. This means it will not destroy any files or assets, it can only create folders.

PLEASE MAKE SURE YOU BACKUP YOUR PROJECT/COMMIT YOUR CHANGES BEFORE YOU USE THE FOLDER STRUCTURE SET UP. WHILE THE FOLDER STRUCTURING TOOL WILL NEVER DELETE FOLDERS/ASSETS, IT IS BETTER TO BE SAFE THAN SORRY. **YOU HAVE BEEN WARNED.**

WE ARE NOT RESPONSIBLE FOR ANY FILE DELETION OR FILE CORRUPTION THAT MAY RESULT FROM USING THE FOLDER STRUCTURE TOOL.

## Tutorial

We recommend you first backup your project if needed. The project structuring tool will call the AssetDatabase to create some folders in the Assets folder. *The folder structuring tool cannot delete files, only create them.* 

When the folder(s) are created, the library will almost completely be rebuilt.

### Step one

<img src="https://drive.google.com/uc?export=view&id=1V8ToBVpdLQyV4hw3J1ZiH9is1Ej7Hhfl" width="380" height="280" allow="autoplay">

Navigate to Window/Project Organizer/Setup Folder Structure

### Step two

<img src="https://drive.google.com/uc?export=view&id=16D-jVViuwR1yIWkryx7P7RqN9kBAz1nK" width="216" height="356" allow="autoplay">

Select the parent and sub folders which you would like to have setup. 

### Step three

<img src="https://drive.google.com/uc?export=view&id=1_nvnGtQtASRJl1bdbnzHWhGJyn32IIoc" width="244" height="346" allow="autoplay">

Click on 'Setup Folders'.

## Notes

Once all of the folders are created and setup, the entire library will be rebuilt. This means for those using Git will notice a 2,000+ file changes. You can ignore it. We recommend you commit your changes immediately after running the folder structuring tool. If you seem to recieve errors about the library whenever you commit, copy the library file to your Unity project from the last commit and try again.