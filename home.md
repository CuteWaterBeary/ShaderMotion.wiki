# Install

Copy this project into your Assets folder in Unity.

# Create a recorder

Select your avatar (the GameObject with human Animator) and click menu `ShaderMotion/Generate Recorder`. The recorder will be created as a SkinnedMeshRenderer, which outputs motion data to screen. The motion data is currently a 6x45 grid of colored blocks on the left side of the screen. For a secondary avatar, you may set `_Id` to 1 so that the motion data moves to the right side.

The `rootBone` property of this SkinnedMeshRenderer determines the origin of root motion. It's the animator's Transform by default but it can be any Transform. You may add an emote/gesture toggle to keep it fixed in world space, so that your locomotion is recorded.

# Create a replayer

Before creating a replayer, you need to combine the skinned meshes in your avatar into one mesh and one material, because the editor script only supports one SkinnedMeshRenderer.

Select the main SkinnedMeshRenderer in your avatar (typically called Body) and click menu `ShaderMotion/Generate Replayer`. The replayer will be created as a SkinnedMeshRenderer, which takes motion data from the global shader texture property `_Motion`.

# Experimental Motion Animator

There is a MonoBehaviour which can drive an animator from the motion texture. If you pair this with a 3rd party runtime animation recording/exporting tool, you can convert motion videos into animation files.

# Example scene

There is an example scene in the project, which requires VRC tutorial avatar and AVPro (trial version is OK). The object `MotionSource/Init` sets up the global shader texture properties. If `MotionSource/PlayerAvatar` is enabled, then the replayer will follow the recorder avatar. If `MotionSource/VideoPlayer` is enabled, then the replayer will follow the encoded motion from the AVPro video player. Beware that AVPro (and therefore VRCSyncVideoStream) render texture is in **gamma space**, so a `Unlit/Gamma` shader is used to render the video. There is another avatar driven by MotionAnimator component.

# Recommended OBS streaming settings

Video:
* Output resolution: 640x360
* FPS value: 60
* If you need bigger resolution or FPS you also need to scale the bitrate below.

Output/Streaming:
* Encoder: NVENC or x264
* Rate Control: CBR
* Bitrate: 600Kbps
* Preset: Quality (NVENC) or veryfast (x264)

Advanced/Video:
* Color Space: 709

# Experimental Smoothening

There is an experimental motion smoothening. It consists of multiple CustomRenderTextures and reduces jittery when the video quality is really bad (e.g. 200Kbps). It outputs motion into global shader texture property `_MotionDecoded`, and a replayer can make use of it by checking `Decoded` in the material.