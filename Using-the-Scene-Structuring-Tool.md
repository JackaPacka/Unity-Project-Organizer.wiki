## Briefing

_What is a scene structure?_ 

A scene structure is a set of empty game objects that separate game objects into categories (Ex: Scene, Lighting, Logic, GUI, etc).

All instances should fit into at least 1 of the 8 scene folders. Scene folders: Scene, Static, Dynamic, Lighting, Logic, GUI, Miscellaneous, and Developer.

## Warnings

The scene structuring tool is nondestructive. This means it will not destroy any game objects/instances. It can only create empty game objects.

PLEASE MAKE SURE YOU BACKUP YOUR PROJECT BEFORE YOU USE THE SCENE STRUCTURING TOOL. WHILE THE SCENE STRUCTURING TOOL WILL NEVER DESTROY GAME OBJECTS/INSTANCES, IT IS BETTER TO BE SAFE THAN SORRY. **YOU HAVE BEEN WARNED.**

WE ARE NOT RESPONSIBLE FOR ANY DELETION OR CORRUPTION THAT MAY RESULT FROM USING THE SCENE STRUCTURING TOOL.

## Tutorial

We recommend you first backup your project if needed. The scene structuring tool will create some folders in the active scene. _The scene structuring tool cannot destroy game objects/instances, only create empty game objects._

### Step one

<img src="https://drive.google.com/uc?export=view&id=1GRQ1Kq1i5QickBCfkwbswCXLRmhAorVy" width="516" height="421" allow="autoplay">

Navigate to 'Window/Project Organizer/Setup/Scene Structure'.

### Step two

<img src="https://drive.google.com/uc?export=view&id=1ZIigR9WVZVe884lGq1F_GaBC2Y4uluAe" width="220" height="237" allow="autoplay">

Select all of the folders you'd like to have set up and click on 'Setup structure'. This will automatically create all of the scene folders for you.

### All done

It's as simple as that.

## Documentation

Instantiating and destroying scene folders is made EXTREMELY easy using the _Scene Tool_. 

### Notes
- Scene folders can only be created in the root of the scene
- An empty game object is only considered a scene folder if it is located in the root of the scene

---
- File: SceneTool.cs
- Namespace: JackedUp.Core

| Type           | Name                                                               | Description                                         |
| ---            | ---                                                                | ---                                                 |
| static boolean | FolderExists(SceneFolders sceneFolder)                             | Returns true if the scene folder exists             |
| static void    | InstantiateFolder(SceneFolders sceneFolder)                        | Instantiates a scene folder with the specified name |
| static void    | DestroyFolder(SceneFolders sceneFolder, bool destroyStoredObjects) | Destroys a scene folder with the specified name     |

### Examples
```cs
private void MyMethod() {
  SceneTool.InstantiateFolder(SceneFolders.Dynamic)
}
```
In this example, we are creating a scene folder called 'Dynamic'.

---
```cs
private void MyMethod() {
  // Lets check to make sure the GUI scene folder exists before attempting to destroy it
  if (!SceneTool.FolderExists(SceneFolders.GUI)
    return;         

  DestroyFolder(SceneFolders.GUI, true)
}
```
In this example, we are destroying the 'GUI' scene folder and destroying all of the game objects/instances stored within the folder.