# Install

Copy this project into your Assets folder in Unity.

# Create a shader recorder

Select your avatar root (the GameObject with humanoid Animator), click the gear icon in Animator inspector, and click menu item `CreateMeshRecorder`. The recorder will be created as a SkinnedMeshRenderer, which outputs motion data to screen. The motion data is currently a 6x45 grid of colored blocks on the left or right side of the screen. The material property "Layer" (0~11) determines it's position. By default the motion data is set to be visible only in **orthographic camera with farClip = 0** in order to reduce interference.

The `rootBone` property of this SkinnedMeshRenderer determines the origin of recording space. It's set to be the recorder by default but it can be any Transform. You may add an emote/gesture toggle to keep it fixed in world space, so that your locomotion is recorded.

# Create a shader player

Select the main renderer (typically a SkinnedMeshRenderer called Body) in your avatar, click the gear icon in Animator inspector, and click menu item `CreateMeshPlayer`. The player will be created as a SkinnedMeshRenderer, which takes motion data from `Motion.renderTexture` by default.

# Create a c# player

There is a MonoBehaviour called MotionPlayer which can drive an animator from the motion texture. Unlike shader player, it requires custom script and won't work in VRChat. The use of c# player is to pair with animation recorder below to export motion as `.anim` file.

# Animation recorder

You can export avatar motion to AnimationClip in play mode. This tool can be found in Animator gear menu `RecordAnimation`.

# Recommended OBS streaming settings

If you plan to stream your motion so that others can view in other worlds, please follow the recommended settings:

Video:
* Output resolution: at least 640x360
* FPS value: 60. Lower fps is very visible in VR

Output/Streaming:
* Bitrate: 400 ~ 800 Kbps. Scale the bitrate properly if your resolution or FPS is larger than the minimum recommended settings above.

Advanced/Video:
* Color Space: 709
* Color Range: Partial