# Software Raycaster

A Wolfenstein 3D-style renderer written in C++17. Everything is drawn on the CPU into a raw pixel buffer, without OpenGL, Vulkan, or any 3D engine. SDL3 is only used for the window, keyboard input, loading assets, and presenting the final frame

## Features

- **DDA raycasting** on a 2D grid map, casting one ray per screen column
- **No fisheye distortion**, using perpendicular distance to the camera plane instead of Euclidean ray length
- **CPU framebuffer** where floor, ceiling, walls, and sprites are drawn per pixel before being uploaded to an `SDL_Texture`
- **Textured walls** sampled via `wallU` from internal `Texture` / `TextureStore` buffers rather than working directly with `SDL_Surface`
- **Billboard sprites** with back-to-front sorting, transparency, and partial wall occlusion using a 1D depth buffer
- **Distance fog** interpolated smoothly from `fogStart` to `fogEnd` across both walls and sprites using the same depth value
- **Smooth movement and collisions** with frame-rate independent controls (`dt`) and separate X/Y checks so the player slides along walls

## How a Frame Is Rendered

1. Read keyboard state (`InputState`) and update player position and rotation with wall collisions (`PlayerController`)
2. Cast rays across the screen (`Raycaster`), draw textured walls with fog into the CPU `FrameBuffer`, and record per-column distances in the 1D depth buffer
3. Sort and draw billboard sprites (`SpriteRenderer`) with depth checks and fog
4. Upload the `FrameBuffer` to an `SDL_Texture` and present it to the window (`SdlPresenter`)
