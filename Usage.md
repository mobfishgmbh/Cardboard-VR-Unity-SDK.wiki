Last Update: 2020.04.20. Version 0.2

This is still work in progress and all the usages are subjected to change.

## Prefab

After setting up a scene, delete the default camera component or object, and simply drag and drop the following prefab into the scene.  
/Assets/Cardboard/Prefabs/CardboardCamera

This prefab contains 3 parts:  
- VR Camera
- Normal Camera without VR (still in development)
- Canvas

VR Camera contains 3 cameras, left right eye cameras, and a post render camera which renders stereo images.

## Unity Setup and Setting

- Disable unity VR setting.
- If you already uses Google's protocol buffer, you can remove Cardboard/Plugins/GoogleProtoBuf.dll, because a comflict may exist when two same dll exists.

## Pre/Post Builds

- This project on iOS requires bitcodes disabled. So post process build script is necessary. Simply add a class (wihout MonoBehaviour) and implement the interface `IPostprocessBuildWithReport`, and in method `OnPostprocessBuild`, call `CardboardEditorHelper.PostProcessXCode`. This demo project already include this class, but once we have unitypackage we won't implement this automatically. 