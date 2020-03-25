> ***See also:***
> * [xeokit-bim-viewer](https://github.com/xeokit/xeokit-bim-viewer) - xeokit's bundled BIM viewer, the fastest way to deploy your BIM models to the Web
> * [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) - a quick guide to building your own custom BIM viewer

## Introduction

In this tutorial you'll learn how to convert your model from an IFC STEP file (either IFC2x3 or IFC4) to geometry and metadata files that can be efficiently loaded into [xeokit](http://xeokit.io), straight off the file system, without relying on cloud storage or a BIM model server. 

To view your model, you can then use [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/), which is the fastest way to get your model on the Web. To use that option, you just need to fork that repository, drop in your model, add some JSON to register it, and you're good to go.

Or, if you're building your custom viewer, you can plug it together yourself from xeokit SDK components and plugins, as described in [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline). 

## Contents

- [Creating an XKT Model](#creating-an-xkt-model)
  * [1. Download an IFC File](#1-download-an-ifc-file)
  * [2. Install CLI Tools](#2-install-cli-tools)
  * [3. Convert IFC to COLLADA](#3-convert-ifc-to-collada)
    + [3.1. Centering the Model](#31-centering-the-model)
    + [3.2. Fixing Missing IfcSpaces](#32-fixing-missing-ifcspaces)
  * [4. Convert COLLADA to glTF](#4-convert-collada-to-gltf)
  * [5. Convert glTF to XKT](#5-convert-gltf-to-xkt)
- [Creating JSON IFC Metadata](#creating-json-ifc-metadata)
  * [1. Install CLI Tool](#1-install-cli-tool)
  * [2. Convert IFC to JSON Metadata](#2-convert-ifc-to-json-metadata)
- [Viewing the Model](#viewing-the-model)
- [Need Help?](#need-help-)


## Creating an XKT Model

### 1. Download an IFC File

We'll use an IFC2x3 model from the [OTC Conference Center](http://openifcmodel.cs.auckland.ac.nz/Model/Details/301) dataset. Note that we could also use IFC4.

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

#### 3.1. Centering the Model
Sometimes the coordinates within an IFC model are translated far from the origin, which can cause the model to become distorted when later converted into ````XKT```` format (see Step 5 below). 

If that happens, try adding the ````--center-model```` option, which makes ````IfcConvert```` center the model at ````[0,0,0]````: 

````bash
./IfcConvert --use-element-guids --center-model OTCConferenceCenter.ifc OTCConferenceCenter.dae
````

#### 3.2. Fixing Missing IfcSpaces

Sometimes ````IfcSpace```` elements may be missing in your converted model.  

````IfcConvert```` will exclude ````IfcSpace```` elements by default. Try running it with an ````--exclude=entities```` argument, to explicitly override that exclusion. Make sure that argument is the last argument on the command.

````bash
ifcconvert --use-element-guids OTCConferenceCenter.ifc OTCConferenceCenter.dae --exclude=entities IfcOpeningElement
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

At this point, as mentioned, we have two options for getting our BIM model on the Web:

1. deploy the model in a fork of [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/), xeokit's bundled IFC viewer, or
2. create our own viewer using xeokit components, as described in [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline).

## Need Help?

Everything here is well-tested and used in production by a [bunch of xeokit users](http://xeokit.io#usedby), so we're confident that this process can work well for you.
 
Sometimes, however, users have benefited from a short consultation to get them started. 

[xeolabs](http://xeolabs.com) can help you with:

- Identifying issues in your IFC models 
- Optimizing your models for fast loading and rendering
- Setting up the model conversion tools
- Setting up a [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/) with your models 
- Pointers on using the [xeokit SDK](http://xeokit.io) to build your custom solution
 
[Get in touch](http://xeolabs.com/contact/) if you could use a little help getting started. 