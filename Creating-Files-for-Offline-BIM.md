> ***See also:***
> * [Viewing BIM Models Offline](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) - loading BIM models from the file system
> * [Viewing Models from BIMServer](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-Models-from-BIMServer) - loading IFC models from BIMServer

## Introduction

## Creating a glTF Model

### 1. Download an IFC file

We'll use IFC models from the [Schependomlaan](https://github.com/openBIMstandards/DataSetSchependomlaan) dataset, which is pretty much the BIM equivalent of the "Utah Teapot". 

### 2. Install Pipeline Tools

We'll use these CLI tools to transform IFC into glTF:

* [ifcConvert](http://ifcopenshell.org/ifcconvert.html) to convert IFC files to DAE
* [COLLADA2GLTF](https://github.com/KhronosGroup/COLLADA2GLTF) to convert DAE to glTF

We'll assume that these are installed relative to the current working directory.

### 3. Convert IFC to COLLADA:

````
./IfcConvert --use-element-guids schependomlaan.ifc  schependomlaan.dae
````

#### 4. Convert COLLADA to glTF

````bash
./COLLADA2GLTF/build/COLLADA2GLTF-bin -i schependomlaan.dae -o schependomlaan.gltf
````

## Creating JSON IFC Metadata

[Work in progress...]