# Bone rotation

Bone rotation is expressed by swing-twist angles, instead of euler angles or quaternion,
for compatibility with Unity's muscle system and straightforward linear interpolation.
Each bone is re-oriented so that x-axis is used for twist (axial motion)
and yz-axes are used for swing (spherical motion).
Swing-twist angles can be converted to quaternion with the following C# code: 

```
Quaternion SwingTwist(Vector3 angles) {
	var anglesYZ = new Vector3(0, angles.y, angles.z);
	return Quaternion.AngleAxis(anglesYZ.magnitude, anglesYZ.normalized)
		* Quaternion.AngleAxis(angles.x, new Vector3(1, 0, 0));
}
```

The bone re-orientation is done by Unity's animation system when avatar is imported.
Its exact axes are given by Unity internal methods `Avatar.GetPostRotation` and `Avatar.GetLimitSign`,
and **it's not the axes of the bone Transform**.
For reference, we provide a table of bone orientations when the avatar is in T-pose,
with Unity's axes convention +X = right, +Y = up, +Z = forward.

| Bone                         | x-axis | y-axis | z-axis | Bone                | x-axis | y-axis | z-axis |
|:-----------------------------|:-------|:-------|:-------|:--------------------|:-------|:-------|:-------|
| Spine/(Upper)Chest/Neck/Head | +Y     | -Z     | -X     | Left UpperLeg/Foot  | -Y     | -Z     | +X     |
| LeftEye                      |        | -Y     | -X     | Left LowerLeg       | -Y     | +Z     | -X     |
| RightEye                     |        | +Y     | -X     | Right UpperLeg/Foot | +Y     | +Z     | +X     |
| Jaw                          |        | TBD    | TBD    | Right LowerLeg      | +Y     | -Z     | -X     |
| Left Shoulder/UpperArm/Hand  | -X     | -Y     | -Z     | Left Thumb          |        | -X-Z   | +Y     |
| Left LowerArm                | -X     | +Z     | -Y     | Left Index/Middle   |        | +Y     | -Z     |
| Right Shoulder/UpperArm/Hand | -X     | +Y     | +Z     | Left Ring/Little    |        | -Y     | -Z     |
| Right LowerArm               | -X     | -Z     | +Y     | Right Thumb         |        | -X+Z   | -Y     |
|                              |        |        |        | Right Index/Middle  |        | -Y     | +Z     |
| Left/Right Toes              |        |        | +X     | Right Ring/Little   |        | +Y     | +Z     |

There are a few things worth noting in the table.
* Some entries are not specified because the bones can't rotate in certain axes.
* Finger orientations are applied to all three bones Proximal/Intermediate/Distal.
* Axes for right limbs can be derived from left ones by flipping signs of ±Y and ±Z.
* X-axis may be the opposite of bone direction, because angle sign is baked into it.
* Some axes, implicitly used by Unity's animation system, have signs flipped to match others.

A bone rotation is computed from its relaxed pose relative to its parent bone.
The relaxed pose, aka motorcycle pose, can be seen in Unity animator when all muscles are set to 0.
**The resulting swing-twist angles should match Unity animator's muscle values up to scaling.**
For example, the yz-angles of the bone `Left Thumb Proximal` should be approximately
the muscle values of `Left Thumb Spread` & `Left Thumb 1 Stretched` multiplied by the bone's angle limit.
However, this is only an *approximation* due to Unity's twist/mass distribution.