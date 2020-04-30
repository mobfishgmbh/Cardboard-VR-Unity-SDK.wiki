Last Update: 2020.04.29. Version 0.3

This is still work in progress and all the usages are subjected to change.

## Software Requirement

Unity 2018.4 or later, Unity C# backend should be .Net Standard, corresponding SDKs needs to be installed on machine. 

Visual Studio or Unity should be taking care of it.

## Prefab

After setting up a scene, delete the default camera component or object, and simply drag and drop the following prefabs into the scene.  
* /Assets/Cardboard/Prefabs/CardboardCamera
* /Assets/Cardboard/Prefabs/CardboardUIOverlay

### CardboardCamera 

CardboardCamera prefab contains 2 GameObject Groups:  
- VR Camera
- Normal Camera without VR (still in development)
And it contains 4 different MonoBehaviours, each has individual purpose:
- `CardboardMainCamera` handles everything with eye camera and no-vr camera (still in dev).
- `CardboardHeadTransform` handles camera orientation on mobile device. This script will be disabled automatically in Editor runtime (in `Awake()`). 
- `SimulateHeadTransform` handles camera orientation in Editor. This script will be automatically enabled in Editor runtime (in `Awake()`). 
- `CardboardPostCamera` is used to render distorted images on Screen.

You can also create your own camera prefab (or camera rig), just make sure `CardboardMainCamera` and `CardboardPostCamera` is attached correctly.

### CardboardUIOverlay

This prefab is used to for displaying overlay. Unity UI System is used in this prefab, and you need an `EventSystem` GameObject in the scene to make button click works.

This UI Overlay contains the following UI Elements:

- QR Scan Button, click it to initiate qr code scanning process. On iOS, a native dialog pupop will show up and ask user to allow camera usage.
- Overlay Panel, it's used to notify user, which cardboard (vendor and model) he's using.
- Continue Button on Overlay Panel. It closes this Overlay Panel.
- Refresh Button. It was used to refresh the cardboard settings (DeviceParams), but now we have qr code callback, so this button is no longer needed.

Except a QR code scan button, everything else is not necessary, you can do everything on your own, just make sure the script you write matches the script `CardboardUIOverlay.cs`. 

## Unity Setup and Setting

- Disable unity VR setting.
- If you already uses Google's protocol buffer, you can remove Cardboard/Plugins/GoogleProtoBuf.dll, because a conflict may exist when two same dll exists.
- "Camera Usage Description" in "Settings for iOS" must be set in order to pass iOS requirement. Camera will be used to scan cardboard profile qr code.

## Pre/Post Builds

- This project on iOS requires bitcodes disabled. So post process build script is necessary. Simply add a class (wihout MonoBehaviour) and implement the interface `IPostprocessBuildWithReport`, and in method `OnPostprocessBuild`, call `CardboardEditorHelper.PostProcessXCode`. This demo project already include this class, but once we have unitypackage we won't implement this automatically. 