## What is xeokit?

The xeokit-sdk is a WebGL-based toolkit from [xeolabs](http://xeolabs.com)
for the development of high-performance Web-based 3D viewers for BIM and
engineering. xeokit-sdk is the product of ten years experience developing
WebGL platforms for medical, BIM and CAD visualization.

## Which WebGL engine is xeokit built on?

xeokit is built around a custom WebGL library purposely designed for
viewing large models for engineering and BIM. The library is derived
from [xeogl](http://xeogl.org), and has been significantly reworked
and extended to focus more efficiently on large-scale model visualization.

## What's the difference between xeokit and xeogl?

xeokit is derived from the xeogl 3D library, and therefore inherits most xeogl
features, such as physically-based rendering.

xeokit adds many more capabilities, however, such as:

 * support for much larger models,
 * classification of models using IFC metadata
 * a library of viewer plugins for BIM and CAD

## What's the license?

The SDK is released under a [GPL V3](https://github.com/xeolabs/xeokit.io/wiki/License) dual-license, which allows free
use for non-commercial purposes, with the option to buy a licence for commercial use.

## What can I expect from xeokit in future?

See the [issues tagged "Roadmap"](https://github.com/xeolabs/xeokit-sdk/labels/type%20-%20roadmap).

## How can I contribute?

See the [Contributor License Agreement](https://github.com/xeolabs/xeokit.io/wiki/Contributor-License-Agreement).

## I found a bug! What do I do?

Please log it with the xeokit-sdk [issue tracker](https://github.com/xeolabs/xeokit-sdk/issues).

## How do I pronounce "xeokit"?

Pronounce it "zee-oh kit". According to the [Urban Dictionary definition](https://www.urbandictionary.com/define.php?term=Xeo) "xeo"
means "innovative ideas that have yet to be discovered". This is a kit that you can use to rapidly build innovative Web-based
visualization solutions for BIM and engineering.

## My IFC models are rotated 90° - how do I fix?
 
This is related to IfcConvert, which always converts models to Z-up: https://github.com/IfcOpenShell/IfcOpenShell/issues/421

xeokit is Y-up by default.

You can adjust for this by setting the Camera to be Z-up:

````javascript
camera.worldAxis = [ 
    1, 0, 0, // Right 
    0, 0, 1, // Up 
    0,-1, 0 // Forward
];
````

or you can rotate your model as you load it:

````javascript
xktLoader.load({ 
    src: "./models/xkt/duplex/duplex.xkt", 
    metaModelSrc: "./metaModels/duplex/metaModel.json", 
    rotation: [90,0,0]
});
````

Note that rotating the model will slow down loading a little bit.


## Where are the IfcSpace elements in my IFC model?

See: [Creating Files for Offline BIM - Fixing Missing IfcSpaces](https://github.com/xeokit/xeokit-sdk/wiki/Creating-Files-for-Offline-BIM#32-fixing-missing-ifcspaces)