> ***See also:***
> * [xeokit-bim-viewer](https://github.com/xeokit/xeokit-bim-viewer) - xeokit's bundled BIM viewer
> * [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) - loading BIM models from the file system

## Introduction

In this tutorial you'll learn how to convert an IFC2x3 file to geometry and metadata files that can be efficiently loaded into [xeokit](http://xeokit.io), straight off the file system, without relying on cloud storage or a BIM model server. 

[![](https://camo.githubusercontent.com/0cbec7fb07199afeca576e4b481148f315fbc7be/687474703a2f2f78656f6b69742e696f2f696d672f646f63732f584b544c6f61646572506c7567696e2f584b544c6f61646572506c7567696e2e706e67)](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_OTCConferenceCenter)

[[Run this example](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_OTCConferenceCenter)]

## Contents

- [Creating an XKT Model](#creating-an-xkt-model)
  * [1. Download an IFC File](#1-download-an-ifc-file)
  * [2. Install CLI Tools](#2-install-cli-tools)
  * [3. Convert IFC to COLLADA](#3-convert-ifc-to-collada)
  * [4. Convert COLLADA to glTF](#4-convert-collada-to-gltf)
  * [5. Convert glTF to XKT](#5-convert-gltf-to-xkt)
- [Creating JSON IFC Metadata](#creating-json-ifc-metadata)
  * [1. Install CLI Tool](#1-install-cli-tool)
  * [2. Convert IFC to JSON Metadata](#2-convert-ifc-to-json-metadata)
- [Viewing the Model](#viewing-the-model)


## Creating an XKT Model

### 1. Download an IFC File

We'll use an IFC2x3 model from the [OTC Conference Center](http://openifcmodel.cs.auckland.ac.nz/Model/Details/301) dataset. 

Note that, for this tutorial, we've renamed our IFC file to ````OTCConferenceCenter.ifc````, just to strip out the spaces in the filename and make it more readable.

### 2. Install CLI Tools

We'll use these CLI tools to transform the IFC file into an ````.XKT```` file:

* [ifcConvert](http://ifcopenshell.org/ifcconvert) (v0.6.0 or later) to convert IFC files to DAE
* [COLLADA2GLTF](https://github.com/KhronosGroup/COLLADA2GLTF) to convert DAE to glTF
* [xokit-gktf-to-xkt](https://github.com/xeokit/xeokit-gltf-to-xkt) to convert glTF into XKT

We'll assume that these are installed relative to the current working directory.

### 3. Convert IFC to COLLADA

Convert the IFC file into a COLLADA file:

````bash
./IfcConvert --use-element-guids OTCConferenceCenter.ifc OTCConferenceCenter.dae
````

Note the ````use-element-guids```` option, which ensures that the IFC product IDs are preserved in the glTF.

Sometimes the coordinates within an IFC model are translated far from the origin, which can cause the model to become distorted when later converted into ````XKT```` format (see Step 5 below). 

If that happens, try adding the ````--center-model```` option, which makes ````IfcConvert```` center the model at ````[0,0,0]````: 

````bash
./IfcConvert --use-element-guids --center-model OTCConferenceCenter.ifc OTCConferenceCenter.dae
````

### 4. Convert COLLADA to glTF

Then convert the COLLADA into a glTF 2.0 file:

````bash
./COLLADA2GLTF/build/COLLADA2GLTF-bin -i OTCConferenceCenter.dae -o OTCConferenceCenter.gltf
````

The glTF file will be a single text file with its geometry data embedded within it. 

### 5. Convert glTF to XKT

Now convert the glTF into an ```XKT``` file:

````bash
gltf2xkt.js -s OTCConferenceCenter.gltf -o OTCConferenceCenter.xkt
````
or
````bash
node gltf2xkt.js -s OTCConferenceCenter.gltf -o OTCConferenceCenter.xkt
````

Now we have the model geometry in a compact format that can be loaded efficiently into xeokit. Next, we'll create the JSON metadata file that we'll be loading alongside the XKT file. 

## Creating JSON IFC Metadata

### 1. Install CLI Tool

Download and install [xeokit-metadata](https://github.com/bimspot/xeokit-metadata), which we'll use to extract the structural hierarchy of the building elements within an ````IFC```` file into xeokit's metadata format. 

### 2. Convert IFC to JSON Metadata

````bash
xeokit-metadata OTCConferenceCenter.ifc OTCConferenceCenter.json
````

## Viewing the Model

Now we have an ````XKT```` file that describes the model geometry, along with a JSON file that specifies
metadata for it. 

At this point, we have two options for getting our BIM model on the Web:

1. deploy the model in a fork of [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/), xeokit's bundled IFC viewer, or
2. create our own viewer using xeokit components, such as [XKTLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js~XKTLoaderPlugin.html) and [TreeViewPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/TreeViewPlugin/TreeViewPlugin.js~TreeViewPlugin.html).

Please see [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/) for more info if you choose that option. 
 
For the purpose of this tutorial, we'll just show how to load your model with [XKTLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js~XKTLoaderPlugin.html). 

````javascript
import {Viewer} from "./../src/viewer/Viewer.js";
import {GLTFLoaderPlugin} from "./../src/viewer/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js";

// Create a Viewer
const viewer = new Viewer({
    canvasId: "myCanvas"
});

// Add a XKTLoaderPlugin
const xktLoader = new XKTLoaderPlugin(viewer);

// Load XKT and metadata
const model = xktLoader.load({
    id: "myModel",
    src: "OTCConferenceCenter.xkt",
    metaModelSrc: "OTCConferenceCenter.json",
});

// Fit camera to model when loaded
model.on("loaded", function() {
    viewer.cameraFlight.jumpTo(model);
});
````
[[Run this example](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_OTCConferenceCenter)]