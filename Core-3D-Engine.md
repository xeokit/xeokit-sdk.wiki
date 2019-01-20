The xeokit-sdk has a complete WebGL-based 3D graphics engine at its core, specifically
designed for viewing models for BIM and engineering.

The engine is derived from [xeogl](http://xeogl.org), and has been significantly reworked
and extended to focus more efficiently on large-scale model visualization.

## Contents

- [Scene Graph](#scene-graph)
- [Metadata](#metadata)
- [Camera](#camera)
- [Dynamic Lights](#dynamic-lights)
- [Material Workflows](#material-workflows)
- [Emphasis Effects](#emphasis-effects)
- [Cross-Sections](#cross-sections)
- [Geometry](#geometry)
- [Geometry Primitives](#geometry-primitives)

## Scene Graph

A scene graph forms the backbone of xeokit's 3D engine. It consists of [Nodes](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html)
than can be composed into hierarchies, with [Meshes](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/mesh/Mesh.js~Mesh.html) at the leaves.

Each Node has it's own dynamic transformation and rendering attributes, which it
applies recursively to the Nodes within its subtree.

A Node can represent a model, a 3D object, or just an anonymous grouping of
child Nodes and Meshes.

Each model that's loaded by plugins such as [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)
is represented within the 3D engine as a tree of Nodes.

We can then dynamically show/hide, emphasize and transform the Nodes within our models.

Optionally, we can also load metadata to classify our models and the objects within them, as summarized next.

## Metadata

We can optionally load metadata into xeokit to apply classification schemas to our models and objects.

To classify a 3D scene, we create a corresponding [MetaScene](), containing a [MetaModel]() for
each model, which contains a [MetaObject]() for each object.

Typically, we use metadata to specify IFC classes and structures for our
models, which we can then use to build UI widgets to navigate them.

#### Defining Metadata Programmatically

At the lowest level, we can build metadata graphs programmatically, as
shown in this [live demo](http://xeolabs.com/xeokit-sdk/examples/#metadata_BasicExample).

#### Loading Metadata with glTF

When loading a model using a plugin like [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html),
can optionally specify a JSON file from which to load metadata for the model.
This supports offline BIM model viewing, where our BIM models are loaded
from the file system, without needing them to reside in IFC data stores in the cloud.

Read more in [Viewing BIM Models Offline](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline).

#### Loading Metadata from BIMServer

The [BIMServerLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)
implicitly loads metadata with each model.

Read more in [Viewing Models from BIMServer](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-Models-from-BIMServer).

## Camera

Each xeokit scene has a [Camera](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/camera/Camera.js~Camera.html) that can be dynamically moved and switched
between different projection types.

xeokit also provides a [CameraControl](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/camera/CameraControl.js~CameraControl.html) to interact with the
Camera using mouse and touch input, which supports various navigation modes, including first-person navigation.

Using a [CameraFlightAnimation](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/camera/CameraFlightAnimation.js~CameraFlightAnimation.html) we can fly or jump the camera to fit
target models and objects in view.

Using a [CameraPathAnimation](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/camera/CameraPathAnimation.js~CameraPathAnimation.html) we can interpolate the Camera along paths,
 to create architectural walk-throughs.

## Dynamic Lights

We can create an unlimited number of dynamic
[PointLights](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/lights/PointLight.js~PointLight.html) and
[DirLights](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/lights/DirLight.js~DirLight.html) in our scenes,
as well as [ReflectionMaps](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/lights/LightMap.js~LightMap.html) and
[LightMaps](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/lights/LightMap.js~LightMap.html).

## Material Workflows

xeokit-sdk supports several types of material workflow, from physically-based
materials for realism, to non-realistic Phong and Lambertian materials for
efficient memory usage and rendering of high-detail models.

Read more in [Material Workflows](https://github.com/xeolabs/xeokit-sdk/wiki/Material-Workflows).

## Emphasis Effects

xeokit's 3D engine has various emphasis effects built into it, to emphasise
objects when they are selected or highlighted.

## Cross-Sections

## Geometry

## Geometry Primitives
