![](http://xeokit.io/img/docs/OBJModelsPlugin/sportsCar.png)

[xeokit](http://xeokit.io) is a software development kit from [xeolabs](http://xeolabs.com) for developing Web-based 3D applications for engineering and BIM.

The SDK is based on [xeogl](http://xeogl.org) and comes with a library of plugins for rapidly building 3D solutions that run in all major browsers on both desktop and mobile platforms. 

# Contents

- [Software Development Kit](#software-development-kit)
- [Supported Model Formats](#supported-model-formats)
- [Tools](#tools)
- [Effects](#effects)
- [Support](#support)

## Software Development Kit

| Feature | Description | Info |
|:--------------------------- | :------------- | :-------- |
| **Offline BIM**     | View BIM models (geometry+metadata) from the file system. | [Tutorial](https://github.com/xeolabs/xeokit-sdk/wiki/https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline)<br>[Demo](http://xeolabs.com/xeokit-sdk/examples/#offlineBIM_OTCConferenceCenter) |
| **BIMServer Support**       | View models from BIMServer. | [Tutorial](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-Models-from-BIMServer)<br>[Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html) |
| **Performant**     | Uses techniques like geometry batching, instancing and quantization to load and render highly detailed models. |   |
| **Extensible**      | Includes a library of plugins to accelerate development of solutions for BIM and engineering. | [Docs](http://xeolabs.com/xeokit-sdk/docs/) |
| **3D Engine**       | Has a fully-featured and extensible 3D scene graph engine at its core. <br><ul><li>Physically based materials</li><li>Optimized for huge models</li></ul>| [Docs](http://xeolabs.com/xeokit-sdk/docs/) |
| **WebGL 1**         | Uses advanced rendering techniques for huge models that run in the stable releases of most major browsers on both desktop and mobile platforms. |   |
| **ECMA 6**          | A clean and extensible codebase written in modern JavaScript. |  |
| **License**         | GPL V3 - [get in touch](http://xeolabs.com) for commercial licensing options. | [License](https://github.com/xeolabs/xeokit-sdk/wiki/License) |

## High-Performance WebGL Library

At the heart of xeokit you get a fully-featured and extensible WebGL engine designed specifically for CAD and BIM.
<br><br>

| Feature | Description | Info |
|:--------------------------- | :------------- | :-------- |
| **Components**       |  <ul><li>Extensible component-based architecture</li></ul> | [Demo]() |
| **Performance**      | <ul><li>Hardware instancing</li> <li>Geometry batching</li><li>State sorted rendering</li></ul> | [Demo]() |
| **Extensibility**    | <ul><li>Create new components</li> <li>Create new drawables on renderer API</li></ul> |  |
| **Scene Graph**      | <ul><li>Dynamically transformable scene graph</li> <li>Dynamic bounding volume hierarchies</li> <li>Plug models into scene graph</li> </ul> | [Demo]() |
| **Metadata**         | <ul><li>Flexible metadata mechanism</li><li>Navigate scene via IFC types and product IDs</li> </ul> | [Demo]() |
| **Materials**        | <ul><li>Metallic/roughness PBR</li> <li>Specular/glossiness PBR</li> <li>Blinn/Phong</li> <li>Lambertian for performance</li> <li>Texture maps</li></ul> | [Demo]() |
| **Geometries**       | <ul><li>Automatic geometry compression</li> <li>GPU-resident geometry for browser performance</li> <li>Geometry primitives</li> <li>Loaders for OBJ, 3DS etc.</li></ul> | [Demo]() |
| **Emphasis Lffects** | <ul><li>Ghosting</li> <li>Highlighting</li> <li>Edge enhancement</li></ul> | [Demo]() |
| **Picking**          | <ul><li>Pick object with mouse</li> <li>Pick object with 3D ray</li> <li>Pick 3D object surface with mouse</li> <li>Pick 3D object surface with ray</li></ul> |   |
| **Camera**           | <ul><li>Perspective</li> <li>Orthographic</li> <li>Custom projections</li><li>First-person</li> <li>Walking mode</li><li>Fly to objects</li> <li>Animate on path</li></ul> |  |
| **Lights**           | <ul><li>Unlimited dynamic lights</li> <li>Light maps</li></ul> |  |

## Supported Model Formats

| Format  | Description | Info |
|:--------------------------- | :------------- | :-------- |
| **BIMServer**       | Load large BIM models from the leading open source IFC data server. | [Tutorial](https://github.com/xeolabs/xeokit-sdk/wiki/Loading-from-BIMServer)<br>[Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html)|
| **glTF** | A royalty-free format for efficient transmission and loading of 3D models that minimizes size and provides an extensible, common publishing format for 3D content tools. | [Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html) | |
| **OBJ** | A common 3D format useful for simple geometries | [Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js~OBJLoaderPlugin.html) |
| **3DXML** | Load CAD models authored in design applications such as SolidWorks | [Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/XML3DLoaderPlugin/XML3DLoaderPlugin.js~XML3DLoaderPlugin.html) |
| **STL** |  A file format used to represent 3D CAD models in stereolithography and other solid freeform fabrication technologies | [Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/STLLoaderPlugin/STLLoaderPlugin.js~STLLoaderPlugin.html) |

## Tools

| Tool  | Description  | Info |
|:--------------------------- | :------------- | :-------- |
| **BCF** | Exchange BCF viewpoints between BIM software systems, to raise issues, provide answers and make comments about a building model. | [Tutorial](https://github.com/xeolabs/xeokit-sdk/wiki/Saving-and-Loading-BCF-Viewpoints)<br>[Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/BCFViewpointsPlugin/BCFViewpointsPlugin.js~BCFViewpointsPlugin.html)|
| **Annotations** | Pin notes onto your 3D models. ||
| **Cross sections** | Create cross-section planes to reveal inner structures. ||
| **Camera animation** | Fly the camera to look at objects, animate the camera long paths, switch between different projections, animate along paths for walk-throughs. ||
| **Bookmarks** | Load and save the entire state of your viewer and its plugins as JSON bookmarks. ||
| **Snapshots** | Capture snapshots of your viewer canvas as JPEG, PNG or GIF. ||
| **Picking** | Select objects and 3D surface positions using mouse or 3D ray-intersections. ||

## Effects

| Format | Description | Info |
|:--------------------------- | :------------- | :-------- |
| **Skyboxes** | Use skyboxes to create backgrounds for your models. ||
| **Emphasis effects** | X-ray views, highlighting and wireframing. ||
| **Realistic materials** | Physically-based rendering for realistic previews. Lambert and Blinn/Phong rendering for massive models.||
| **Lights** | Unlimited dynamic light sources, image-based lighting. ||

## Support

Need one-to-one support? We can help you. We have options to help you based on an hourly rate, case-based, or even partnerships on exploitation.
<br><br>
Contact [lindsay.kay@xeolabs.com](mailto:lindsay.kay@xeolabs.com) to discuss options.