## Briefing

_What is an objects container?_ 

An objects container is a runtime game object storage method that stores game objects inside empty game objects, called containers. The objects container allows you to mark game objects as persistent so that they won't be destroyed when the scene changes.

If you have objects inside of your scene that you'd like stored inside of an object container, you can use the 'Move To Objects Container' component. This will move the object to the specified containers and then automatically destroy itself.

## Move To Object Container Component Tutorial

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

---
- File: ObjectsContainer.cs
- Namespace: JackedUp.Core

| Type                         | Name                                                                | Description                                                         |
| ---                          | ---                                                                 | ---                                                                 
                    |
| static Transform             | RootObjectContainer                                                 | The root transform of the object containers                         
                    |
| static List<ObjectContainer> | ObjectContainers                                                    | A list of all of the object containers                              
                    |
| static ObjectContainer       | GetContainerFolderByName(string name)                               | Returns the object container with the requested name, if one exists |
| static void                  | MoveGameObjectToContainerFolder(ContainerObject newContainerObject) | Moves the container object into its requested container           |

### Examples
```cs
private void MyMethod(Transform objectTransform) {
  var newContainerObject = new ContainerObject {
    objectContainerName = "My Container",
    containerObject = objectTransform,
    isPersistent = true
  };
            
  ObjectsContainer.MoveGameObjectToContainerFolder(newContainerObject);
}
```
In this example, we are moving an object into a container called 'My Container'. The object is being marked as persistent so that it will not be destroyed when the scene changes.