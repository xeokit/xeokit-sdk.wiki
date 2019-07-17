> ***See also:***
> * [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) - loading BIM models from the file system
> * [Viewing Models from BIMServer](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-Models-from-BIMServer) - loading IFC models from BIMServer
> * [XKT Format](https://github.com/xeokit/xeokit-sdk/wiki/XKT-Format) - ````.xkt```` format specification


## Introduction

The [XKTLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js~XKTLoaderPlugin.html) loads models from xeokit's optimized *````.xkt````* format.  The *````.xkt````* format is a single BLOB, compressed using geometry quantization and [zlib]([zlib](http://www.zlib.net/)). See [XKT Format](https://github.com/xeokit/xeokit-sdk/wiki/XKT-Format) for the format specification.

Use the [xeokit-gltf-to-xkt](https://github.com/xeokit/xeokit-gltf-to-xkt) tool to convert your ````glTF```` files to *````.xkt````* format.

The ````xeokit-gltf-to-xkt```` tool and the  [XKTLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js~XKTLoaderPlugin.html) are based on prototypes by [Toni Marti](https://github.com/tmarti) at [uniZite](https://www.unizite.com/login) - find the original discussion around those prototypes [here](https://github.com/xeokit/xeokit-sdk/issues/48#).

## Contents

- [Features](#features)
- [Limitations](#limitations)
- [Example](#example)
- [Creating ````.xkt```` Files](#creating-----xkt-----files)
- [Performance](#performance)
    + [File Sizes](#file-sizes)
    + [Loading Times](#loading-times)
    
## Features

* Loads models efficiently from a compact format optimized for xeokit.
* Load multiple models into the same scene.
* Set the position, scale and rotation of each model as you load it.
* Optionally load accompanying IFC metadata for each model. [[*Run example*](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_Schependomlaan)]
* Filter which IFC types get loaded. [[*Run example*](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_includeTypes)]
* Configure initial default appearances for IFC types. [[*Run example*](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_objectDefaults)]
* Set a custom data source for .xkt and IFC metadata files. [[*Run example*](https://xeokit.github.io/xeokit-sdk/examples/#loading_XKT_dataSource)]

## Limitations

* Does not support textures or physically-based materials.
* Represents each loaded model  model with a [PerformanceModel](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/scene/PerformanceModel/PerformanceModel.js~PerformanceModel.html), which does not retain geometry in browser memory (meaning you can't access the geometry data once it's loaded).

## Example

* [Run this example](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_OTCConferenceCenter)

[![XKTLoaderPlugin](http://xeokit.io/img/docs/XKTLoaderPlugin/XKTLoaderPlugin.png)](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_OTCConferenceCenter)
 
 ````JavaScript
import {Viewer} from "../src/viewer/Viewer.js";
import {XKTLoaderPlugin} from "../src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js";

const viewer = new Viewer({
    canvasId: "myCanvas"
});

const xktLoader = new XKTLoaderPlugin(viewer);

const model = xktLoader.load({ 
    id: "myModel",
    src: "./models/xkt/OTCConferenceCenter/OTCConferenceCenter.xkt",
    metaModelSrc: "./metaModels/OTCConferenceCenter/metaModel.json"
});
````

## Creating ````.xkt```` Files

To create ````.xkt```` files, we transform them from glTF using the Node.js-based [xeokit-gltf-to-xkt](https://github.com/xeokit/xeokit-gltf-to-xkt) tool. 

This tool currently only works with glTF files with base64-encoded binary data embedded in the JSON. 

If the glTF was created from IFC files using the techniques described in *[Creating Files for Offline BIM](https://github.com/xeokit/xeokit-sdk/wiki/Creating-Files-for-Offline-BIM)*, then the IDs of the objects in the ````.xkt```` will continue to have the original product IDs from the IFC files.

## Performance

#### File Sizes

The glTF files are not compact, since their geometry is represented as buffers containing uncompressed floating-point values, embedded within the JSON as base-64 strings. 

Once converted to ````.xkt````, however, models are much more compact. The geometry positions are quantized to 16-bit integers, the normals are oct-encoded to 8-bit integers, and then all the data is further compressed using [pako](https://github.com/nodeca/pako), which uses the lossless Deflate data compression algorithm.

| Model | Triangles  | ````glTF```` | ````.xkt```` |
| ------------- | ------------- | ------------- |------------- |
| Duplex | 66M |  1.4 MB | 0.4 MB |
| Schependomlaan | 66M | 23.1 MB  | 1.7 MB |
| OTCConferenceCenter  | 66M | 48.4 MB  | 8.5 MB |

#### Loading Times

The table below shows comparative loading times for our three test models. Note that these times include the time taken to load the accompanying IFC JSON file for each model.

Note also that in our examples the xeokit JavaScript files are not optimized (not concatenated and minified) and actually take longer to load than the ````.xkt```` files themselves.

| Model  | ````glTF```` | ````.xkt```` |
| ------------- | ------------- |------------- |
| Duplex | 1.5 Sec | 0.34 Sec |
| Schependomlaan  | 3.57 Sec  | 0.79 Sec |
| OTCConferenceCenter  |  7.93 Sec |  1.55 Sec |
