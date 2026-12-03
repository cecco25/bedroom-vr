# Bedroom VR

A 3D recreation of a small bedroom, modelled in Blender and assembled in Unity. It is the project for the [Laboratorio di Realtà Virtuale e Realtà Aumentata I](https://www.damianoperri.it/courses/VirtualReality/2025-2026/) course (A.A. 2025-2026, Dr. Damiano Perri). The course asks for a 3D scene recreated with Blender and Unity, and this one is based on the photo below.

<p align="center">
  <img src="reference.webp" alt="Reference photo of the bedroom" width="400">
</p>

The scene contains the room and the furniture from the photo: the blue daybed with its pillows and bedcloth, the gaming chair, the ficus, the round wall light, the floor lamp, the shelf and bookshelf, both carpets, and the desk in the foreground with headphones, a laptop and a glass of water. Each object was modelled in Blender, exported as FBX, and textured in Unity with URP materials. The lighting is baked, and a Cinemachine camera moves around the room on a loop.

## Requirements

- Unity 6 (6000.3.10f1). Other 6000.3 versions should work, but this is the one the project was saved with.
- Unity Hub, to open the project.

The packages (URP 17.3, Input System, Cinemachine and the rest) are listed in `Packages/manifest.json`, and Unity downloads them the first time you open the project.

## How to run it

1. Clone the repository:

   ```bash
   git clone https://github.com/cecco25/bedroom-vr.git
   ```

2. In Unity Hub, click **Add > Add project from disk** and pick the `bedroom-vr` folder.
3. Open it with Unity 6000.3.10f1. The first import takes a few minutes because Unity rebuilds the `Library` folder.
4. Open `Assets/Scenes/SampleScene.unity`.
5. Press **Play**. The camera starts moving on its own.

To make a standalone build, go to **File > Build Profiles**, choose your platform and click **Build**. `SampleScene` is already in the scene list.

## How the scene is built

### Models and materials

The scene has 29 instances of the FBX models, each one dropped in as a prefab. All 23 materials use the URP Lit shader with the color, normal and roughness maps exported from Blender. The glass of water and one material on the room model (`Textures/room/Material.mat`, white at 85% opacity) are transparent, and the floor lamp bulb has an emissive material so that it glows.

### Lighting

There are two lights:

- A directional light set to Mixed, with soft shadows and a 5500 K color temperature.
- A rectangular area light set to Baked, with a light blue tint. Area lights in URP work only in baked lighting.

Both are baked with the Progressive GPU lightmapper (4 bounces, 512 samples, lightmaps up to 2048 px) in Baked Indirect mode. The result is the two lightmaps in `Assets/Scenes/SampleScene/`. If you move a light or an object, open **Window > Rendering > Lighting** and click **Generate Lighting** to bake again.

Two baked reflection probes with box projection handle reflections. One covers the whole room at 128 px. The other sits on the round wall mirror at 256 px, so the mirror shows a sharper image of the room.

### Post-processing

A Global Volume applies the `SampleSceneProfile` profile. It has Bloom (intensity 0.4, threshold 1), Vignette (0.37), Neutral tonemapping, Color Adjustments, and Shadows Midtones Highlights. Motion Blur is in the profile but switched off.

### Camera

Cinemachine 3 moves the camera. The `Dolly Spline` object is a closed spline with 8 knots that runs around the room, smoothed by a `CinemachineSplineSmoother`. The `Dolly Cart` rides along it at a fixed speed of 0.4 using Automatic Dolly, so it starts on Play and keeps looping. The `CinemachineCamera` follows the cart with Hard Lock To Target, keeps pointing at the `Dolly Spline` object's position with Hard Look At, and has a 75° field of view. The `CinemachineBrain` on `MainCamera` copies this view to the real camera every frame.

`MainCamera` also has an Animator with the `camera_anim` clip, but that clip has no keyframes and does not move anything.

## Project layout

| Folder             | Contents                                                                |
| ------------------ | ----------------------------------------------------------------------- |
| `Assets/Scenes`    | `SampleScene.unity`, its baked lightmaps, and the FBX models            |
| `Assets/Textures`  | Textures and materials, one folder per object                           |
| `Assets/Materials` | Shared materials                                                        |
| `Assets/Animation` | The `camera_anim` clip (empty) and the `MainCamera` Animator controller |
| `Assets/Settings`  | URP pipeline assets for PC and mobile, plus the volume profiles         |
| `Blender`          | One `.blend` source file per object, with the textures it uses (Blender 5.1) |
