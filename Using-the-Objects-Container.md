## Briefing

_What is an objects container?_ 

An objects container is a runtime game object storage technique that stores game objects inside empty game objects, called containers. The objects container allows you to mark game objects as persistent so that they won't be destroyed when the scene changes.

If you have objects inside of your scene that you'd like stored inside of an object container, you can use the 'Move To Objects Container' component. This will move the object to the specified containers and then automatically destroy itself.

## Move To Object Container Tutorial

All game objects you reference inside of the 'Move To Objects Container' component must follow these criteria:
- Game object must exist inside of the scene
- Cannot reference the same game object multiple times

### Step one

<img src="https://drive.google.com/uc?export=view&id=10laiKV2vb6C2Iy5MPX5uXv1DrNqA7LCY" width="366" height="306" allow="autoplay">

Add the 'Add To Objects Container' component to your game object.

### Step two

<img src="https://drive.google.com/uc?export=view&id=1hrvt6wZYa4YDwIOtj1T0r1W0ICichSjV" width="202" height="96" allow="autoplay">

Press the plus icon to add an entry.

### Step three

<img src="https://drive.google.com/uc?export=view&id=1HPX7ONy1KdiWa0QLbjNG822Zacyz63uo" width="508" height="293" allow="autoplay">

- Select the name of the container. If a container by that name already exists, the game object will be added to the preexisting container
- Assign the transform of the game object you'd like to move
- Select if the object should be persistent. Persistent objects will not be destroyed when the scene is changed

### Step four

<img src="https://drive.google.com/uc?export=view&id=1rRrNn456WIpiefUcc9AGnhzp_-SuisNv" width="503" height="284" allow="autoplay">

Add as many entries as you'd like by pressing the plus icon.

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