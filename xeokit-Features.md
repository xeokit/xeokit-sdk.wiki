![](http://xeokit.io/img/docs/OBJModelsPlugin/sportsCar.png)

**xeokit** is a software development kit from [xeolabs](http://xeolabs.com) for developing Web-based 3D applications for engineering and BIM.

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
| **Offline BIM**     | View BIM models (geometry+metadata) from the file system. | [Demo](http://xeolabs.com/xeokit-sdk/examples/#offlineBIM_OTCConferenceCenter) |
| **BIMServer Support**       | View models from BIMServer. | [Tutorial](https://github.com/xeolabs/xeokit-sdk/wiki/Loading-BIM-Models-from-BIMServer)<br>[Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html) |
| **Performant**     | Uses techniques like geometry batching, instancing and quantization to load and render highly detailed models. |   |
| **Extensible**      | Includes a library of plugins to accelerate development of solutions for BIM and engineering. | [Docs](http://xeolabs.com/xeokit-sdk/docs/) |
| **3D Engine**       | Has a fully-featured and extensible 3D scene graph engine at its core. | [Docs](http://xeolabs.com/xeokit-sdk/docs/) |
| **WebGL 1**         | Uses advanced rendering techniques for huge models that run in the stable releases of most major browsers on both desktop and mobile platforms. |   |
| **ECMA 6**          | A clean and extensible codebase written in modern JavaScript. |  |
| **License**         | GPL V3 - [get in touch](http://xeolabs.com) for commercial licensing options. | [License](https://github.com/xeolabs/xeokit-sdk/wiki/License) |

## Supported Model Formats

| Format  | Description | Info |
|:--------------------------- | :------------- | :-------- |
| **BIMServer**       | Load large BIM models from the leading open source IFC data server. | [Tutorial](https://github.com/xeolabs/xeokit-sdk/wiki/Loading-BIM-Models-from-BIMServer)<br>[Docs](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html)|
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