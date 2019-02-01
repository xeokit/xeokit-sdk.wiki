Use xeokit's [PerformanceModel](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/PerformanceModel/PerformanceModel.js~PerformanceModel.html) to construct
high-performance model representations that render efficiently and use less memory.

## PerformanceModel Structure

 * A PerformanceModel represents each of its elements with an [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html).
 * Each [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html) has one or more meshes that define its shape.
 * Each mesh has either its own unique geometry, or shares a geometry with other meshes.

## Geometry Batching and Instancing

PerformanceModel uses geometry batching to render unique geometries, combining them
into a single set of VBOs that it renders in one draw call. The VBOs also contain additional per-vertex attribute arrays to
feed rendering state (visibility, color, effects etc) for each unique geometry's mesh into the vertex shader.

PerformanceModel uses geometry instancing to render shared geometries. For each shared geometry, PerformanceModel combines per-instance
rendering state in the same set of instanced attribute arrays, to render all instances of each shared geometry in one
draw call. Because batching duplicates the rendering state for each vertex, instancing is much more efficient in terms of
memory and GPU bandwidth usage.

## Static Transforms

Transforms within a PerformanceModel are static, ie. they cannot be dynamically
translated, rotated and scaled the way {@link Node}s and {@link Mesh}es can.

## GPU-Resident Geometry

For low memory footprint, PerformanceModel stores its geometries in GPU only. GPU-resident geometry is
not readable by JavaScript.

## Picking

PerformanceModel supports picking of entire {@link Entity}s, but does not yet support picking of 3D positions on their surfaces.

## Emphasis Effects

PerformanceModel uses the {@link Scene}'s {@link Scene#ghostMaterial}, {@link Scene#highlightMaterial},
{@link Scene#selectedMaterial} and {@link Scene#edgeMaterial} to define the appearance of their {@link Entity}s when emphasised.

## Example 1: Geometry Instancing

In the example below, we'll use a [PerformanceModel](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/PerformanceModel/PerformanceModel.js~PerformanceModel.html)
to build a simple table model using geometry instancing.

We'll start by adding a reusable box-shaped geometry to our PerformanceModel.

Then, for each of the objects in our table we'll add an [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html)
that has a mesh that instances our box geometry, with a transform, color and other per-instance properties.

[Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html)is the abstract base class for components that represent models,
objects, or anonymous visible elements. An Entity has a unique ID and can be individually shown, hidden, selected,
highlighted, ghosted, culled, picked and clipped, and has its own World-space boundary.

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#PerformanceModel_instancing).

[![](http://xeokit.io/img/docs/sceneGraph.png)](http://xeolabs.com/xeokit-sdk/examples/#PerformanceModel_instancing)

````javascript
import {Viewer} from "../src/viewer/Viewer.js";
import {PerformanceModel} from "../src/scene/PerformanceModels/PerformanceModel.js";

const viewer = new Viewer({
    canvasId: "myCanvas",
    transparent: true
});

viewer.scene.camera.eye = [-21.80, 4.01, 6.56];
viewer.scene.camera.look = [0, -5.75, 0];
viewer.scene.camera.up = [0.37, 0.91, -0.11];

// Build a PerformanceModel representing a table with four legs, using geometry instancing
const performanceModel = new PerformanceModel(viewer.scene, {
    id: "table",
    isModel: true, // <----------------- Represents a model, registers PerformanceModel by ID on viewer.scene.models
    position: [0, 0, 0],
    scale: [1, 1, 1],
    rotation: [0, 0, 0]
});

// Create a reusable geometry within the PerformanceModel
// We'll instance this geometry by five meshes
performanceModel.createGeometry({

    id: "myBoxGeometry",

    // The primitive type - allowed values are "points", "lines", "line-loop", "line-strip",
    // "triangles", "triangle-strip" and "triangle-fan".
    // See the OpenGL/WebGL specification docs for how the coordinate arrays are supposed to be laid out.
    primitive: "triangles",

    // The vertices - eight for our cube, each
    // one spanning three array elements for X,Y and Z
    positions: [
        1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, // v0-v1-v2-v3 front
        1, 1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, // v0-v3-v4-v1 right
        1, 1, 1, 1, 1, -1, -1, 1, -1, -1, 1, 1, // v0-v1-v6-v1 top
        -1, 1, 1, -1, 1, -1, -1, -1, -1, -1, -1, 1, // v1-v6-v7-v2 left
        -1, -1, -1, 1, -1, -1, 1, -1, 1, -1, -1, 1, // v7-v4-v3-v2 bottom
        1, -1, -1, -1, -1, -1, -1, 1, -1, 1, 1, -1 // v4-v7-v6-v1 back
    ],

    // Normal vectors, one for each vertex
    normals: [
        0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, // v0-v1-v2-v3 front
        1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, // v0-v3-v4-v5 right
        0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, // v0-v5-v6-v1 top
        -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, // v1-v6-v7-v2 left
        0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, // v7-v4-v3-v2 bottom
        0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1 // v4-v7-v6-v5 back
    ],

    // Indices - these organise the positions and and normals
    // into geometric primitives in accordance with the "primitive" parameter,
    // in this case a set of three indices for each triangle.
    //
    // Note that each triangle is specified in counter-clockwise winding order.
    //
    indices: [
        0, 1, 2, 0, 2, 3, // front
        4, 5, 6, 4, 6, 7, // right
        8, 9, 10, 8, 10, 11, // top
        12, 13, 14, 12, 14, 15, // left
        16, 17, 18, 16, 18, 19, // bottom
        20, 21, 22, 20, 22, 23
    ]
});

// Red table leg

performanceModel.createMesh({
    id: "redLegMesh",
    geometryId: "myBoxGeometry",
    position: [-4, -6, -4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [1, 0.3, 0.3]
});

performanceModel.createEntity({ 
    id: "redLeg",
    meshIds: ["redLegMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Green table leg

performanceModel.createMesh({
    id: "greenLegMesh",
    geometryId: "myBoxGeometry",
    position: [4, -6, -4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [0.3, 1.0, 0.3]
});

performanceModel.createEntity({ 
    id: "greenLeg",
    meshIds: ["greenLegMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Blue table leg

performanceModel.createMesh({
    id: "blueLegMesh",
    geometryId: "myBoxGeometry",
    position: [4, -6, 4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [0.3, 0.3, 1.0]
});

performanceModel.createEntity({ 
    id: "blueLeg",
    meshIds: ["blueLegMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Yellow table leg

performanceModel.createMesh({
    id: "yellowLegMesh",
    geometryId: "myBoxGeometry",
    position: [-4, -6, 4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [1.0, 1.0, 0.0]
});

performanceModel.createEntity({ 
    id: "yellowLeg",
    meshIds: ["yellowLegMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Purple table top

performanceModel.createMesh({
    id: "purpleTableTopMesh",
    geometryId: "myBoxGeometry",
    position: [0, -3, 0],
    scale: [6, 0.5, 6],
    rotation: [0, 0, 0],
    color: [1.0, 0.3, 1.0]
});

performanceModel.createEntity({ 
    id: "purpleTableTop",
    meshIds: ["purpleTableTopMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});
````

### Finalizing a PerformanceModel

Before we can use our PerformanceModel, we need to **finalize** it. Internally, this causes the PerformanceModel to build the
vertex buffer objects (VBOs) that support our geometry instances. When using geometry batching (see next example),
this causes PerformanceModel to build the VBOs that combine the batched geometries. Note that you can do both instancing and
batching within the same PerformanceModel.

Once finalized, we can't add anything more to our PerformanceModel.

```` javascript
performanceModel.finalize();
````

### Finding Nodes

````javascript
// Get the whole table model
const table = viewer.scene.models["table"];

// Get some leg objects
const redLeg = viewer.scene.objects["redLeg"];
const greenLeg = viewer.scene.objects["greenLeg"];
const blueLeg = viewer.scene.objects["blueLeg"];
````

## Example 2: Geometry Batching

Let's once more use a [PerformanceModel](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/PerformanceModel/PerformanceModel.js~PerformanceModel.html)
to build the simple table model, this time using geometry batching.

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#PerformanceModel_batching).

[![](http://xeokit.io/img/docs/sceneGraph.png)](http://xeolabs.com/xeokit-sdk/examples/#PerformanceModel_batching)

````javascript
import {Viewer} from "../src/viewer/Viewer.js";
import {PerformanceModel} from "../src/scene/PerformanceModel/PerformanceModel.js";

const viewer = new Viewer({
    canvasId: "myCanvas",
    transparent: true
});

viewer.scene.camera.eye = [-21.80, 4.01, 6.56];
viewer.scene.camera.look = [0, -5.75, 0];
viewer.scene.camera.up = [0.37, 0.91, -0.11];

// Create a PerformanceModel representing a table with four legs, using geometry batching
const performanceModel = new PerformanceModel(viewer.scene, {
    id: "table",
    isModel: true, // <--------------------- Represents a model, registers PerformanceModel by ID on viewer.scene.models
    position: [0, 0, 0],
    scale: [1, 1, 1],
    rotation: [0, 0, 0]
});

// Red table leg

performanceModel.createMesh({
    id: "redLegMesh",

    // The primitive type - allowed values are "points", "lines", "line-loop", "line-strip",
    // "triangles", "triangle-strip" and "triangle-fan".
    // See the OpenGL/WebGL specification docs for how the coordinate arrays are supposed to be laid out.
    primitive: "triangles",

    // The vertices - eight for our cube, each
    // one spanning three array elements for X,Y and Z
    positions: [
        1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, // v0-v1-v2-v3 front
        1, 1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, // v0-v3-v4-v1 right
        1, 1, 1, 1, 1, -1, -1, 1, -1, -1, 1, 1, // v0-v1-v6-v1 top
        -1, 1, 1, -1, 1, -1, -1, -1, -1, -1, -1, 1, // v1-v6-v7-v2 left
        -1, -1, -1, 1, -1, -1, 1, -1, 1, -1, -1, 1, // v7-v4-v3-v2 bottom
        1, -1, -1, -1, -1, -1, -1, 1, -1, 1, 1, -1 // v4-v7-v6-v1 back
    ],

    // Normal vectors, one for each vertex
    normals: [
        0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, // v0-v1-v2-v3 front
        1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, // v0-v3-v4-v5 right
        0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, // v0-v5-v6-v1 top
        -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, // v1-v6-v7-v2 left
        0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, // v7-v4-v3-v2 bottom
        0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1 // v4-v7-v6-v5 back
    ],

    // Indices - these organise the positions and and normals
    // into geometric primitives in accordance with the "primitive" parameter,
    // in this case a set of three indices for each triangle.
    //
    // Note that each triangle is specified in counter-clockwise winding order.
    //
    indices: [
        0, 1, 2, 0, 2, 3, // front
        4, 5, 6, 4, 6, 7, // right
        8, 9, 10, 8, 10, 11, // top
        12, 13, 14, 12, 14, 15, // left
        16, 17, 18, 16, 18, 19, // bottom
        20, 21, 22, 20, 22, 23
    ],

    position: [-4, -6, -4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [1, 0.3, 0.3]
});

performanceModel.createEntity({
    id: "redLeg",
    meshIds: ["redLegMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Green table leg

performanceModel.createMesh({
    id: "greenLegMesh",
    primitive: "triangles",
    positions: [
        1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1,
        1, 1, 1, 1, 1, -1, -1, 1, -1, -1, 1, 1, -1, 1, 1, -1, 1, -1, -1, -1, -1, -1, -1, 1,
        -1, -1, -1, 1, -1, -1, 1, -1, 1, -1, -1, 1, 1, -1, -1, -1, -1, -1, -1, 1, -1, 1, 1, -1
    ],
    normals: [
        0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0,
        -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1
    ],
    indices: [
        0, 1, 2, 0, 2, 3, 4, 5, 6, 4, 6, 7, 8, 9, 10, 8, 10, 11, 12, 13, 14, 12, 14, 15,
        16, 17, 18, 16, 18, 19, 20, 21, 22, 20, 22, 23
    ],
    position: [4, -6, -4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [0.3, 1.0, 0.3]
});

performanceModel.createEntity({
    id: "greenLeg",
    meshIds: ["greenLegMesh"],
    isObject: true // <----------------- Represents a model, registers Entity by ID on viewer.scene.objects
});

// Blue table leg

performanceModel.createMesh({
    id: "blueLegMesh",
    positions: [
        1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, -1, 1,
        -1, -1, 1, 1, -1, 1, 1, -1, 1, -1, -1, -1, -1, -1, -1, 1, -1, -1, -1, 1, -1, -1, 1, -1, 1, -1, -1, 1, 1,
        -1, -1, -1, -1, -1, -1, 1, -1, 1, 1, -1
    ],
    normals: [
        0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0,
        -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0,
        -1, 0, 0, -1
    ],
    indices: [
        0, 1, 2, 0, 2, 3, 4, 5, 6, 4, 6, 7, 8, 9, 10, 8, 10, 11, 12, 13, 14, 12, 14, 15, 16, 17, 18, 16, 18, 19,
        20, 21, 22, 20, 22, 23
    ],
    position: [4, -6, 4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [0.3, 0.3, 1.0]
});

performanceModel.createEntity({
    id: "blueLeg",
    meshIds: ["blueLegMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Yellow table leg object

performanceModel.createMesh({
    id: "yellowLegMesh",
    positions: [
        1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, -1, 1,
        -1, -1, 1, 1, -1, 1, 1, -1, 1, -1, -1, -1, -1, -1, -1, 1, -1, -1, -1, 1, -1, -1, 1, -1, 1, -1, -1, 1, 1,
        -1, -1, -1, -1, -1, -1, 1, -1, 1, 1, -1
    ],
    normals: [
        0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0,
        -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1
    ],
    indices: [
        0, 1, 2, 0, 2, 3, 4, 5, 6, 4, 6, 7, 8, 9, 10, 8, 10, 11, 12, 13, 14, 12, 14, 15, 16, 17, 18, 16, 18, 19,
        20, 21, 22, 20, 22, 23
    ],
    position: [-4, -6, 4],
    scale: [1, 3, 1],
    rotation: [0, 0, 0],
    color: [1.0, 1.0, 0.0]
});

performanceModel.createEntity({
    id: "yellowLeg",
    meshIds: ["yellowLegMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Purple table top

performanceModel.createMesh({
    id: "purpleTableTopMesh",
    positions: [
        1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, 1, 1, -1, -1, 1, 1, -1, 1, 1, 1, 1, 1, -1, -1, 1,
        -1, -1, 1, 1, -1, 1, 1, -1, 1, -1, -1, -1, -1, -1, -1, 1, -1, -1, -1, 1, -1, -1, 1, -1, 1, -1, -1, 1, 1,
        -1, -1, -1, -1, -1, -1, 1, -1, 1, 1, -1
    ],
    normals: [
        0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0,
        -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, 0, 0, -1
    ],
    indices: [
        0, 1, 2, 0, 2, 3, 4, 5, 6, 4, 6, 7, 8, 9, 10, 8, 10, 11, 12, 13, 14, 12, 14, 15, 16, 17, 18, 16, 18, 19,
        20, 21, 22, 20, 22, 23
    ],
    position: [0, -3, 0],
    scale: [6, 0.5, 6],
    rotation: [0, 0, 0],
    color: [1.0, 0.3, 1.0]
});

performanceModel.createEntity({
    id: "purpleTableTop",
    meshIds: ["purpleTableTopMesh"],
    isObject: true // <----------------- Represents an object, registers Entity by ID on viewer.scene.objects
});

// Finalize the PerformanceModel.

performanceModel.finalize();

// Find BigModelNodes by their model and object IDs

// Get the whole table model
const table = viewer.scene.models["table"];

// Get some leg objects
const redLeg = viewer.scene.objects["redLeg"];
const greenLeg = viewer.scene.objects["greenLeg"];
const blueLeg = viewer.scene.objects["blueLeg"];
````