# Install

Copy this project into your Assets folder in Unity.

# Create a recorder

Select your avatar (the GameObject with human Animator) and click menu `ShaderMotion/Generate Recorder`. The recorder will be created as a SkinnedMeshRenderer, which outputs motion data to screen. Its rootBone property determines the anchor of root motion.

# Create a replayer

Before creating a replayer, you need to combine the skinned meshes in your avatar into one mesh and one material, because the editor script only supports one SkinnedMeshRenderer.

Select the main SkinnedMeshRenderer in your avatar (typically called Body) and click menu `ShaderMotion/Generate Replayer`. The replayer will be created as a SkinnedMeshRenderer, which takes motion data from the global shader texture property `_Motion`.

# Example

There is an example scene in the project, which requires VRC tutorial avatar and AVPro (trial version is OK). The object `MotionSource/Init` sets up the global shader texture properties. If `MotionSource/PlayerAvatar` is enabled, then the replayer will follow the recorder avatar. If `MotionSource/VideoPlayer` is enabled, then the replayer will follow the encoded motion from the AVPro video player, which is set to a TopazChat server by default. Beware that AVPro (and therefore VRCSyncVideoStream) render texture is in **gamma space**, so a `Unlit/Gamma` shader is used to render the video.

# Recommended OBS streaming settings

Video:
* Output resolution: 640x360
* FPS value: 30
* If you need bigger resolution or FPS you also need to scale the bitrate below.

Output/Streaming:
* Encoder: NVENC or x264
* Rate Control: CBR
* Bitrate: 600Kbps. It's even (barely) working for 200Kbps!
* Preset: Quality (NVENC) or veryfast (x264)

Advanced/Video:
* Color Space: 709

If you are only streaming the encoded motion, and don't care about the rest of the video:

Output/Streaming:
* Rate Control: CQP (NVENC) or CBR (x264)
* QP Level: 45 (NVENC)
* Preset: Low-Latency (NVENC) or veryfast (x264)
* x64 options: `qp=45 no-deblock`

# Experimental Smoothening

There is an experimental motion smoothening. It consists of multiple CustomRenderTextures and reduces jittery when the video quality is really bad (e.g. 200Kbps). It outputs motion into global shader texture property `_MotionDecoded`, and a replayer can make use of it by checking `Decoded` in the material.