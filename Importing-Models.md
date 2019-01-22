xeokit-sdk can load multiple models from a variety of source formats into
the same 3D scene. xeokit represents a 3D scene as a secene graph, which is
hierarchy of [Nodes](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html),
in which [Meshes](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/mesh/Mesh.js~Mesh.html) are the drawable elements at the leaves.

Each of xeokit's model loader plugins creates a tree of [Nodes](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html)
in which the root Node represents the model itself.

 * See [Scene Graphs](https://github.com/xeolabs/xeokit-sdk/wiki/Scene-Graphs) for more info on scene graphs.

## Example

In the example below, we'll use a [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)
to load the Schependomlaan house model and a [OBJLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js~OBJLoaderPlugin.html)
to load a model of a car.

We'll use a [Node](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html) to contain
them in a simple scene graph, scaled down a bit, and we'll add a [Mesh](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/mesh/Mesh.js~Mesh.html)
to represent the green ground plane.

The ground plane Mesh gets a plane-shaped [Geometry](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/geometry/Geometry.js~Geometry.html)
created by a [buildPlaneGeometry](http://xeolabs.com/xeokit-sdk/docs/function/index.html#static-function-buildPlaneGeometry) builder function.

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#sceneGraph_SceneGraphWithModels).

[![](http://xeokit.io/img/docs/sceneGraphWithModels.png)](http://xeolabs.com/xeokit-sdk/examples/#sceneGraph_SceneGraphWithModels)


```` JavaScript
import {Viewer} from "../src/viewer/Viewer.js";
import {Node} from "../src/scene/nodes/Node.js";
import {OBJLoaderPlugin} from "../src/viewer/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js";
import {GLTFLoaderPlugin} from "../src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js";
import {Mesh} from "../src/scene/mesh/Mesh.js";
import {buildPlaneGeometry} from "../src/scene/geometry/builders/buildPlaneGeometry.js";
import {ReadableGeometry} from "../src/scene/geometry/ReadableGeometry.js";
import {PhongMaterial} from "../src/scene/materials/PhongMaterial.js";

 const viewer = new Viewer({
     canvasId: "myCanvas"
 });

 const objLoader = new OBJLoaderPlugin(viewer);
 const gltfLoader = new GLTFLoaderPlugin(viewer);

 new Node(viewer.scene, {

     scale: [.5, .5, .5], // Scale the whole scene down a bit

     children: [

         // Car

         objLoader.load({ // Returns a Node that will be registered on Viewer#scene#models
             id: "myModel",
             src: "./models/obj/sportsCar/sportsCar.obj",
             position: [-5, -1, 0],
         }),

         // House

         gltfLoader.load({ // Returns a Node that will be registered on Viewer#scene#models
             id: "myModel2",
             src: "./models/gltf/schependomlaan/scene.gltf",
             metaModelSrc: "./metaModels/schependomlaan/metaModel.json", // Creates a MetaObject instances in scene.metaScene.metaObjects
             rotation: [0, 50, 0],
             edges: true
         }),

         // Ground plane

         new Mesh(viewer.scene, {
             geometry: buildPlaneGeometry(ReadableGeometry, viewer.scene, {
                 xSize: 500,
                 zSize: 500
             }),
             material: new PhongMaterial(viewer.scene, {
                 diffuse: [0.4, 1.0, 0.4],
                 backfaces: true
             }),
             position: [0, -1.0, 0],
             pickable: false,
             collidable: false
         })
     ]
 });
````
