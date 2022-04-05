## Briefing

_What is a folder structure?_ 

A folder structure is a set of folders that separate your project files into categories and subcategories (Ex: Models, Scripts, Textures, etc).

There are two folder types: parent folders and subfolders. Parent folders are located inside the assets directory. Subfolders are located inside parent folders.

All project files should fit into at least 1 of the 17 parent folders. Parent folders: Animations, Audio, Materials, Models, Prefabs, Resources, Scenes, Scripts, Textures, Shaders, Fonts, Physics, Editor, Settings, Plugins, Extensions, and Presets.

Subfolders can be named whatever you want. Although, the folder structuring tool window only allows you to create specific subfolders (for now).

## Warnings

The folder structuring tool is nondestructive. This means it will not delete any folders or files, it can only create folders.

PLEASE MAKE SURE YOU BACKUP YOUR PROJECT BEFORE YOU USE THE FOLDER STRUCTURING TOOL. WHILE THE FOLDER STRUCTURING TOOL WILL NEVER DELETE FOLDERS OR FILES, IT IS BETTER TO BE SAFE THAN SORRY. **YOU HAVE BEEN WARNED.**

WE ARE NOT RESPONSIBLE FOR ANY FILE DELETION OR FILE CORRUPTION THAT MAY RESULT FROM USING THE FOLDER STRUCTURING TOOL.

## Tutorial

We recommend you first backup your project if needed. The project structuring tool will call the AssetDatabase to create some folders in the Assets folder. _The folder structuring tool cannot delete files, only create them._

**GitHub users:** If you notice that your commit is a bunch of library changes, you need to fix your .gitignore. Watch [this](https://www.youtube.com/watch?v=qpXxcvS-g3g&t=338s) amazing video created by Brackeys. The link should take you straight to the part where he talks about fixing the .gitignore.

### Step one

<img src="https://drive.google.com/uc?export=view&id=1k5t7RnK8vFQuA9ql3tEokkM8Yn1gYooE" width="698" height="443" allow="autoplay">

Navigate to 'Window/Project Organizer/Setup/Folder Structure'.

### Step two

<img src="https://drive.google.com/uc?export=view&id=1YF0kjnU1fWVt81rMAF8k2CRdboWIK7Xt" width="216" height="385" allow="autoplay">

Select all of the folders you'd like to have set up and click on 'Setup structure'. This will automatically create all of the folders for you.

### All done

It's as simple as that.

## Documentation

Creating and deleting folders is made EXTREMELY easy using the _Folder Tool_. 

### Notes
- You cannot create duplicate folders
- Subfolders must be located inside parent folders
- You cannot create/delete folders during play mode
- You cannot create/delete subfolders inside subfolders
- You can only create/delete folders inside of the assets directory
- If you attempt to create a subfolder inside of a parent folder that doesn't exist, the parent folder will be created automatically

---
- File: FolderTool.cs
- Namespace: JackedUp.Core

| Type            | Name                                                                  | Description                                             |
| ---             | ---                                                                   | ---                                                     |
| constant string | ROOT_FOLDER                                                           | The root project folder                                 |
| static boolean  | FolderExists(ParentFolders parentFolder, string subfolderName = null) | Returns true if the folder at the specified path exists |
| static void     | CreateFolder(ParentFolders parentFolder, string subfolderName = null) | Creates a folder at the specified path                  |
| static void     | DeleteFolder(ParentFolders parentFolder, string subfolderName = null) | Deletes a folder at the specified path                  |

### Examples
```cs
private void MyMethod() {
  FolderTool.CreateFolder(ParentFolders.Models);
}
```
In this example, we are creating the 'Models' parent folder.

---
```cs
private void MyMethod() {
  FolderTool.CreateFolder(ParentFolders.Audio, "Player");
}
```
In this example, we are creating a subfolder called 'Player' inside of the 'Audio' parent folder.

_Note:_ If the 'Audio' parent folder doesn't exist, it will be created.

---
```cs
private void MyMethod() {
  // Lets check to make sure the Assets/Animations folder exists before attempting to delete it
  if (!FolderTool.FolderExists(ParentFolders.Animations)
    return;         

  FolderTool.DeleteFolder(ParentFolders.Animations);
}
```
In this example, we are deleting the 'Animations' parent folder. This includes all files inside the 'Animations' parent folder.

---
```cs
private void MyMethod() {
  // Lets check to make sure the Assets/Textures/Developer folder exists before attempting to delete it
  if (!FolderTool.FolderExists(ParentFolders.Textures, "Developer")
    return;         

  FolderTool.DeleteFolder(ParentFolders.Textures, "Developer");
}
```
In this example, we are deleting a subfolder called 'Developer' inside of the 'Textures' parent folder. This includes all files inside the 'Developer' subfolder.