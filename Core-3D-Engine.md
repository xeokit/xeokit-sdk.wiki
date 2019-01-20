The xeokit-sdk has a complete WebGL-based 3D graphics engine at its core, specifically
designed for viewing models for BIM and engineering.

The engine is derived from [xeogl](http://xeogl.org), and has been significantly reworked
and extended to focus more efficiently on large-scale model visualization.

## Contents

- [Scene Graph](#scene-graph)
- [Metadata](#metadata)
- [Camera and Projections](#camera-and-projections)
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

Optionally, we can also load metadata to classify our models and the objects within them, as described next.

## Metadata

We can optionally load metadata into xeokit to apply classification schemas to our models and objects.

To classify a 3D scene, we create a corresponding [MetaScene](), containing a [MetaModel]() for
each model, which contains a [MetaObject]() for each object.

Typically, we use metadata to specify IFC classes and structures for our models.

### Defining Metadata Programmatically

At the lowest level, we can build metadata graphs programmatically, as shown in this [live demo](http://xeolabs.com/xeokit-sdk/examples/#metadata_BasicExample).

## Loading Metadata for glTF

When loading a model using a plugin like [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html),
can optionally specify a JSON file from which to load metadata for the model. This supports offline BIM model viewing, where our
BIM models are loaded from the file system, without needing them to reside in IFC data stores in the cloud.

### Loading Metadata from BIMServer

The [BIMServerLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)


## Camera and Projections
## Dynamic Lights
## Material Workflows
## Emphasis Effects
## Cross-Sections
## Geometry
## Geometry Primitives
