# Install

Copy this project into your Assets folder in Unity.

# Create a shader recorder

Select your avatar (the GameObject with humanoid Animator) and click menu `ShaderMotion/Create Shader Recorder`. The recorder will be created as a SkinnedMeshRenderer, which outputs motion data to screen. The motion data is currently a 6x45 grid of colored blocks on the left or right side of the screen. The material property "Layer" determines it's on left or right. By default the motion data is set to be visible only in **orthographic camera with farClip = 0** in order to reduce interference.

The `rootBone` property of this SkinnedMeshRenderer determines the origin of recording space. It's set to be the recorder by default but it can be any Transform. You may add an emote/gesture toggle to keep it fixed in world space, so that your locomotion is recorded.

# Create a shader player

Before creating a player, you need to combine the skinned meshes in your avatar into one mesh and one material, because the editor script only supports one SkinnedMeshRenderer.

Select the main SkinnedMeshRenderer in your avatar (typically called Body) and click menu `ShaderMotion/Create Shader Player`. The player will be created as a SkinnedMeshRenderer, which takes motion data from the global shader texture property `_Motion`.

# Create a c# player

There is a MonoBehaviour which can drive an animator from the motion texture. Unlike shader player, it requires custom script and won't work in VRChat. The use of c# player is to pair with animation recorder below to export motion as `.anim` file.

# Animation recorder

You can export avatar motion to AnimationClip in play mode. This tool can be found in `ShaderMotion/Record Humanoid Animation`.

# Example scene

There is an example scene in the project. The is an avatar with shader recorder, an avatar with shader player, and an avatar with c# player. The object `MotionSource/Init` sets up the global shader texture properties. If `MotionSource/Avatar` is enabled, then two avatars with players will follow the recorder avatar. If `MotionSource/Video` is enabled, then the players will follow the encoded motion from the video player. There are two examples of video player, one using the built-in VideoPlayer component, and one using AVPro (trial version is OK).

# Recommended OBS streaming settings

If you plan to stream your motion so that others can view in other worlds, please follow the recommended settings:

Video:
* Output resolution: 640x360
* FPS value: 60
* If you need bigger resolution or FPS you also need to scale the bitrate below.

Output/Streaming:
* Encoder: NVENC or x264
* Rate Control: CBR
* Bitrate: 400 ~ 800 Kbps

Advanced/Video:
* Color Space: 709
* Color Range: Partial

# Experimental Smoothening

There was an experimental motion smoothening. It's currently deprecated because the new motion encoding system is smooth enough.