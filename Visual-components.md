# Introduction

While ProtoJam is not an asset library, it does include a small collection of visual resources and custom nodes to help you build your game faster.

# Prototyping materials

While developing a level, it's often beneficial to construct geometry and items from a checkerboard grid material to help judge scale in relation to the player. To this end, ProtoJam provides two grid types in four different colors in addition to a shader you can use to create custom grids.

## Model grid materials

The model grid materials align their grid cells to the model's local coordinates meaning the grid does not shift when the mesh moves. Each cell is 0.25m. This is ideal for meshes intended to move like props.

|||
|:--|:-:|
| model_grid_dark_material | <img width="127" height="64" alt="dark" src="https://github.com/user-attachments/assets/23d5b7cb-6f10-4e34-abdc-9f15653fbdb3" /> |
| model_grid_light_material | <img width="127" height="64" alt="light" src="https://github.com/user-attachments/assets/943c9b72-e525-4244-b6d1-9a348a193572" /> |
| model_grid_orange_material | <img width="127" height="64" alt="orange" src="https://github.com/user-attachments/assets/e6aaad10-fb62-444a-8f04-f7f76b48a74b" /> |
| model_grid_placeholder_material | <img width="127" height="64" alt="placeholder" src="https://github.com/user-attachments/assets/c7c4d33d-c86b-4ac2-9720-ef821944594f" /> |

## World grid materials

The world grid materials align their grid cells to the world coordinates meaning the cells will remain in place even if the mesh moves. Each cell is 0.25m. This is ideal for constructing CSG geometry with a consistent repeating grid.

|||
|:--|:-:|
| world_grid_dark_material | <img width="127" height="64" alt="dark" src="https://github.com/user-attachments/assets/23d5b7cb-6f10-4e34-abdc-9f15653fbdb3" /> |
| world_grid_light_material | <img width="127" height="64" alt="light" src="https://github.com/user-attachments/assets/943c9b72-e525-4244-b6d1-9a348a193572" /> |
| world_grid_orange_material | <img width="127" height="64" alt="orange" src="https://github.com/user-attachments/assets/e6aaad10-fb62-444a-8f04-f7f76b48a74b" /> |
| world_grid_placeholder_material | <img width="127" height="64" alt="placeholder" src="https://github.com/user-attachments/assets/c7c4d33d-c86b-4ac2-9720-ef821944594f" /> |

## Custom grid materials

To create custom grids, make a `ShaderMaterial` with `checkerboard_shader` as its shader and modify the parameters as desired:

* **color_a:** The first cell color
* **color_b:** The second cell color
* **cells:** How many cells per meter
* **world_coordinates:** Whether the cells will be in world space (`true`) or model space (`false`)

<img width="765" height="615" alt="custom" src="https://github.com/user-attachments/assets/aefc94db-c531-4926-a5a6-1e026c64d8bd" />

# Item bob component

Bobbing collectable objects up and down has been a common trope in games for decades. While not complicated to implement, doing so without causing adjacent items to bob in sync can be tedious. ProtoJam provides a custom `SineBob3D` component which can be used to bob a target `Node3D` without the hassle.

Simply add a `SineBob3D` to your scene, set the **target** node to whatever object you want to bob, and configure the **speed** and **amplitude** to your liking. Adjusting the **phase_shift** will control how out-of-phase adjacent target nodes are. It is recommended to place all visual components of a pickup under a `Node3D` and target that rather than targeting the root node.

<img width="960" height="399" alt="sine-bob-config" src="https://github.com/user-attachments/assets/135f131a-95ae-4bbf-9238-6721a73b0172" />

<img width="256" height="224" alt="sine-bob-3d" src="https://github.com/user-attachments/assets/170f3280-35b7-4a95-865c-04b046261c83" />