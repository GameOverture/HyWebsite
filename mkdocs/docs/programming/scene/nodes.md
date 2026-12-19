**Nodes** in HyEngine refer to the provided C++ class declarations of [Prefab](../../editor/prefabs/index.md) and [Entity](../../editor/entities.md) instances. These nodes can be thought of as components to assemble [Entities](./entities.md). Every **Node** class is apart of the same hierarchy. 

## Instantiating Nodes

A node's memory address is part of its identity. Upon construction a pointer is automatically registered within `HyScene` for upkeep and processing. For all intents and purposes nodes are address-stable objects that connot be moved. Move semantics have been marked as `delete` throughout the node hierarchy to prevent modifying this established registered address.

Nodes must only be instantiated after the engine has initialized, therefore nodes cannot be declared `static`.

Otherwise there is a robust API with direct construction, copy construction, copy assignment, and dynamically allocating nodes.

By default all nodes upon construction have:

- Their visibility set to true.
- Their position set to `(0,0)` (or `(0,0,0)` for 3D nodes) relative to either the world origin or their parent entity if provided.
- Their display order set to `0`.

But they will not be considered "loaded"...

----

If a node requires assets to be loaded, their constructors will take a `HyNodePath`(1) (and the optional parent entity pointer)
{ .annotate }

1.  A `HyNodePath` wraps a `std::string` to identify a [Prefab](../../editor/prefabs/index.md) made in **HyEditor**. The string is a case-insensitive path of each prefix and name, delimited with `/`s. For example: `#!cpp "RootPrefix/SubPrefix/ItemName"`

``` cpp
// Dynamically allocate a sprite node without a parent
HySprite2d *pSprite = HY_NEW HySprite2d("GameSprites/Dancer"); // Lives in world space

// Dynamically allocate a sprite node that is a child of `pEntity`
HyEntity2d *pEntity = HY_NEW HyEntity2d();
HySprite2d *pChildSprite = HY_NEW HySprite2d("GameSprites/Dancer", pEntity); // Relative to `pEntity`
```
!!! abstract "Detect memory leaks with `HY_NEW`"
    When using Visual Studio, replace any useage of the `#!cpp new` keyword with `HY_NEW` instead. When the program is shut down gracefully, if there is any dynamically allocated memory that wasn't freed, it will be reported in the Output log. (Note this does not work when using placement `#!cpp new`)

<div class="grid" markdown>
The lifetime of the node instance follows a two-stage RAII (Resource Acquisition Is Initialization) pattern.<br><br>Node construction only registers itself with the engine, but does not load assets. Assets are acquired only when `Load()` is invoked.<br><br>Harmony reference-counts individual assets, allowing multiple nodes to share them without loading the same asset more than once. An asset is automatically unloaded when its reference count reaches zero.

| Stage      | Behavior                          |
| ---------- | ------------------------------------ |
| Construction | :material-new-box:{.hyindicator}ㅤAutomatic `HyScene` registration and optionally attach to explicitly supplied parent entity. No assets are loaded.  |
| `Load()`   | :material-numeric-positive-1:{.hyindicator}ㅤAll asset dependencies have their reference count incremented, loading them as needed. |
| `Unload()` | :material-numeric-negative-1:{.hyindicator}ㅤAsset dependencies decrement their reference count. Assets are freed when the count reaches zero. |
| Destruction             | :material-close:{.hyindicator}ㅤAutomatically unregisters with `HyScene` and if loaded, decrements its asset references.  |

</div>

The [Prefab](../../editor/prefabs/index.md) used to initialize the Node may reference assets such as textures or audio that will need to be loaded. This needs to be explicitly done by calling the `Load()` function (or via the parent entity's `Load()` function that contains the node).
``` cpp
// Load the sprite's required assets asynchronously
pSprite->Load();

// Or load all child nodes at once contained within an entity
pEntity->Load(); // This will load `pChildSprite`
```

Loading occurs on a separate thread, so no blocking occurs. If the node is marked as visible and within the view frustum, it will pop into existence as it is loaded. An entire level may be a `HyEntity2d`, where all the children (and children's children..) are what makes up the level. The game programmer could for instance put up a loading screen and check the level entity's `IsLoaded()` and determine when everything is ready to be viewed.

``` cpp
if (pSprite->IsLoaded())
    // The sprite is ready to be used

if (pEntity->IsLoaded())
    // All child nodes including `pChildSprite` are loaded and ready to be used
```

Internally, Harmony uses a reference counting system to manage asset loading and unloading, so that multiple nodes using the same asset do not cause redundant loads. 

When a node falls out of scope, is deleted, or has its `Unload()` function called, the reference count for each asset it uses is decremented. When an asset's reference count reaches zero, it is unloaded from memory automatically.

!!! tip "Hot-loading assets"
    You may want to keep certain assets you know will be used frequently loaded in memory by creating a hidden node that uses them. For example, you can create a hidden sprite node that uses a texture you know will be used often. As long as this hidden node remains loaded, the texture will stay in memory, allowing other nodes to use it without incurring load times.

## Transforming Nodes

The `HyAnimFloat` class wraps a `#!cpp float` value that can be set directly, offsetted, or animated over time, typically with tweens (easing functions). `HyAnimVec2` and `HyAnimVec3` classes wrap multiple `HyAnimFloat`'s to represent 2D and 3D vectors.

A node's position, rotation, and scale are represented using these animated classes, and are accessed via the `.pos`, `.rot`, and `.scale` member variables respectively.
``` cpp
pSprite->pos.Set(-100.0f, 0.0f);         // Set position directly
pSprite->pos = glm::vec2(-100.0f, 0.0f); // Set position directly

// Move right and grow larger (linearly) over 2.5 seconds
pSprite->pos.Tween(100.0f, 0.0f, 2.5f);
pSprite->scale.Tween(1.5f, 1.5f, 2.5f);
```

`HyAnimFloat` and `HyAnimVec`'s are very robust and share a similar API. 

## Types

The tabs below give overviews of the various types of built-in **Item Nodes** 

=== "![Sprite](../../img/editor/Sprite.png) Sprite"  
    Single image or animated sprite. Rendered onto a quad in 2D or 3D space.

=== "![TextureQuad](../../img/editor/AtlasFrame.png) TextureQuad"

=== "![Text](../../img/editor/Text.png) Text"

=== "![Tile Map](../../img/editor/TileMap.png) Tile Map"

=== "![Particle Effect](../../img/editor/Particles.png) Particles"

=== "![Model](../../img/editor/Model.png) Model"

=== "![Audio](../../img/editor/Audio.png) Audio"

## Parent Relationship

| Operation      | Parent relationship                      |
| ---------- | -------------------------------------------- |
| Default construction | Use explicitly supplied pParent    |
| Copy construction | Always detached (nullptr)             |
| Copy assignment | Preserve destination's parent           |
| Move construction | Deleted |
| Move assignment | Deleted |
| Destruction | Unregister from scene and detach from parent |

`HyEntity2d` does not own its child nodes, but rather acts as a container for them. When an entity is destroyed, it will detach its child nodes. 

## Node Hierarchy

Below shows where each **Item Node** (in orange) is located in the hierarchy.

``` mermaid
---
config:
  class:
    hideEmptyMembersBox: true
  layout: elk
---
classDiagram

IHyNode <|-- IHyNode2d
IHyNode <|-- IHyNode3d
IHyNode2d <|-- HyCamera2d
IHyNode3d <|-- HyCamera3d
IHyNode2d <|-- IHyLoadable2d
IHyNode3d <|-- IHyLoadable3d
IHyLoadable2d <|-- HyAudio2d
IHyLoadable3d <|-- HyAudio3d
IHyLoadable2d <|-- IHyBody2d
IHyLoadable3d <|-- IHyBody3d
IHyBody2d <|-- HyEntity2d
IHyBody3d <|-- HyEntity3d
IHyBody2d <|-- IHyDrawable2d
IHyBody3d <|-- IHyDrawable3d
IHyDrawable2d <|-- HySprite2d
IHyDrawable2d <|-- HyText2d
IHyDrawable2d <|-- HyTileMap2d
IHyDrawable3d <|-- HySprite3d
IHyDrawable3d <|-- HyText3d
IHyDrawable3d <|-- HyTileMap3d

class HyCamera2d:::Camera
class HyCamera3d:::Camera
class HyAudio2d:::Concrete
class HyAudio3d:::Concrete
class HyEntity2d:::Entity
class HyEntity3d:::Entity
class HySprite2d:::Concrete
class HyText2d:::Concrete
class HyTileMap2d:::Concrete
class HySprite3d:::Concrete
class HyText3d:::Concrete
class HyTileMap3d:::Concrete

classDef Camera :,stroke-width:2px,stroke:#333333,
classDef Concrete :,stroke-width:2px,stroke:#FA5A0A,
classDef Entity :,stroke-width:2px,stroke:#FF3333,
```

!!! note ""
    For clarity, not all node classes are shown in the diagram above. All the ommitted **Item Nodes** derive either from `IHyDrawable2d` or `IHyDrawable3d`

Each layer in the hierarchy add enough functionality to slot an **Item Node** class into, while keeping shared functionality of the previous layers. This results in clean API across nodes, reusable code, and a compact memory footprint.

<div class="grid" markdown>

``` mermaid
classDiagram

IHyNode <|-- IHyNode2d
IHyNode2d <|-- HyCamera2d
IHyNode2d <|-- IHyLoadable2d
IHyLoadable2d <|-- HyAudio2d
IHyLoadable2d <|-- IHyBody2d
IHyBody2d <|-- HyEntity2d
IHyBody2d <|-- IHyDrawable2d
IHyDrawable2d <|-- HySprite2d
IHyDrawable2d <|-- HyText2d
IHyDrawable2d <|-- HyTileMap2d
```


Base class `IHyNode` for all scene nodes. It keeps track of its type, whether it's visible, and whether it updates during a [Game Pause](./index.md#pausing-the-game).  
2D or 3D

</div>
