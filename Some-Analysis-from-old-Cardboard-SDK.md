Just my notes, no garantee if these are correct.

## Cardboard Profile

profile is a float array, fix length 13, detail: GvrDevice.cs

## How Stereo View is generated

- Detail in GvrPostRender.cs
- RenderTexture is used for left and right eye camera, both camera shares the same RenderTexture object, one for left side, another for the right side. central object: GvrViewer.StereoScreen
- When native supported, it uses native method, called using GL.IssuePluginEvent, and passes GetNativeTexturePtr() as id through another native method
- When native not supported, it uses Graphics.DrawMeshNow(). Mesh detail should be the same as new plugin.

## UI

- It was generated using GL class.
- Not sure if Unity UI works after Graphics.DrawMeshNow().