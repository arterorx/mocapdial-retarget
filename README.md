# MocapDial Retarget

A free Blender add-on that puts the motion of an animated skeleton on your own character and keys it frame by frame. One button, no constraints left behind.

![Blender 4.2+](https://img.shields.io/badge/Blender-4.2%2B-E87D0D?logo=blender&logoColor=white)
![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)
![Version 1.1.0](https://img.shields.io/badge/version-1.1.0-brightgreen)

![Left: the source video. Right: a character in Blender after Retarget and Bake.](docs/demo.gif)

*Left: the source video. Right: a character in Blender after Retarget and Bake.*

I made it for [MocapDial](https://mocapdial.app), my Mac app that turns a video of a person into a moving skeleton. Since version 1.1.0 the add-on also takes motion from Mixamo skeletons and from other BVH and FBX files, so you can use it without MocapDial.

## What it does

- Moves motion from one armature to another: 19 bones, from the hips to the hands and feet.
- Finds bones by name on both sides: MocapDial, Mixamo (any prefix or none), Blender's Human armature, Rigify.
- Takes any other bone names through a table you fill in, for the skeleton, the character or both.
- Works when the two rest poses differ: T-pose or A-pose, another facing, another size, another place in the scene.
- Keeps the character on the floor and scales the steps to its leg length.
- Keys a generated Rigify rig on its FK controls and switches the limbs to FK for you.
- Keeps two people from one MocapDial clip in their places.
- Does not use the network and needs no other program.

## Install

1. Download `mocapdial_retarget-1.1.0.zip` from the [latest release](../../releases/latest). Do not unpack it.
2. In Blender: **Edit > Preferences > Get Extensions**.
3. Open the small menu in the top right corner and choose **Install from Disk**.
4. Pick the zip.

Needs Blender 4.2 or later. I checked it in Blender 4.2.23 LTS and 5.2.3 LTS on a Mac with Apple silicon.

## Use

1. Import the file with the motion: **File > Import > FBX** or **Motion Capture (.bvh)**. For a BVH file from MocapDial set Scale to 0.01.
2. In the 3D viewport choose **View > Sidebar** and open the **MocapDial** tab.
3. **Skeleton**: the armature that moves. **Character**: the armature of your character.
4. Under each of them the panel says how many of the 19 bones it found.
5. Click **Retarget and Bake**.

![The panel after Retarget and Bake](docs/panel.png)

Your character now has its own keys on every frame, so you can delete the imported skeleton.

No character yet? Turn on the built-in Rigify add-on, then **Add > Armature > Human (Meta-Rig)** gives you one to try with.

### If the bone names are not recognised

Set **Its Bone Names** on that side to **My Own Table** and pick a bone for each row. Rows you leave empty are left out. The hips are required, and at least 8 bones in all. **Fill In From Bone Names** fills the rows it can guess and keeps the bones you picked by hand.

![My Own Table for a skeleton with unknown bone names](docs/table.png)

### Options

- **Move Over the Floor**. On: the character travels as the person did. Off: it stays where it is.
- **Start at the Skeleton**. The character starts where the skeleton stands instead of where you placed it. With two MocapDial skeletons in the scene it is ticked for you.

## What it does not do

- Fingers, toes and the face. In a spine of more than two parts the extra parts stay as they are.
- Feet are not locked to the floor and hands do not hold on to things. A character with other proportions may slide a little.
- If one side rests in an A-pose and the other in a T-pose, the arms point the right way but can be rolled about their own length by up to about 15 degrees.
- Rest poses that are not standing can bend knees and elbows the wrong way. The add-on warns about it.
- Names are matched by spelling only. Files with their own names need the table.

I checked it with MocapDial files, one real Mixamo skeleton (walking and running) and skeletons under other names. I have not tried it on files from every program. If yours does not work, please [open an issue](../../issues) and tell me which program made the file.

## What changed in 1.1.0

- Motion from Mixamo and other BVH and FBX skeletons, with a bone table for each side.
- Hands on a Rigify rig follow the skeleton's hands. In 1.0.0 they came out bent by about 54 degrees.
- The character stands on the floor. In 1.0.0 the Human armature hung a few centimetres above it.

![A hand on a Rigify rig: 1.0.0 on the left, 1.1.0 on the right](docs/hands-before-after.png)

## How it works

For every pair of bones the add-on takes how far the skeleton's bone has turned from its rest pose, measured in the scene's own axes, and turns your bone by the same amount from its rest pose. Bone roll plays no part in that, so rigs with any roll convention work. For arms and legs the two rest poses are lined up first, so a straight arm stays straight. The hips travel along the same path, scaled by the ratio of leg lengths.

The whole add-on is one file: [`mocapdial_retarget/__init__.py`](mocapdial_retarget/__init__.py).

## Build from source

```
blender --command extension build --source-dir mocapdial_retarget --output-dir dist
blender --command extension validate dist/mocapdial_retarget-1.1.0.zip
```

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

Made by Armen Ter-Oganezov. Guide with more pictures: [mocapdial.app/blender-retarget-addon](https://mocapdial.app/blender-retarget-addon/).
