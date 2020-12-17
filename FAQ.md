## Contents

- [What is xeokit?](#what-is-xeokit-)
- [Which WebGL engine is xeokit built on?](#which-webgl-engine-is-xeokit-built-on-)
- [What's the difference between xeokit and xeogl?](#what-s-the-difference-between-xeokit-and-xeogl-)
- [What's the license?](#what-s-the-license-)
- [What can I expect from xeokit in future?](#what-can-i-expect-from-xeokit-in-future-)
- [How can I contribute?](#how-can-i-contribute-)
- [I found a bug! What do I do?](#i-found-a-bug--what-do-i-do-)
- [How do I pronounce "xeokit"?](#how-do-i-pronounce--xeokit--)
- [My IFC models are rotated 90° - how do I fix?](#my-ifc-models-are-rotated-90----how-do-i-fix-)
- [What is xeokit's "double precision" feature?](#what-is-xeokit-s--double-precision--feature-)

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

 * faster loading 
 * faster rendering and interaction 
 * double-precision rendering
 * classification of models using IFC metadata
 * a library of viewer plugins for BIM and CAD

## What's the license?

The SDK is dual-licensed. It's provided under the [GPL V3](https://github.com/xeolabs/xeokit.io/wiki/License) license 
for non-commercial use. 

For commercial use, you will need a custom license - [get in contact](http://xeokit.io/index.html?foo=2#pricing) if you need one.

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

## What is xeokit's "double precision" feature?

The numeric precision of WebGL, and most graphics hardware, is only accurate to approximately 7 numeric 
places. This is called *single precision* accuracy.

IFC models, however, often contain very large and precise coordinate values, especially when they are positioned far from the 
global IFC coordinate origin, or when they are simply geographically large, with fine features. 

When we load such models into a normal WebGL-based 3D library, or BIM viewer, that does not emulate double precision in some 
way, we'll see visible rounding errors as the library renders the model. This is known as "rounding jitter".

xeokit-sdk, and the xeokit-gltf-to-xkt model converter tool, solve rounding jitter by emulating double-precision. To use 
the double-precision feature, you'll need 

1. use [````xeokit-sdk````](https://github.com/xeokit/xeokit-sdk) 1.4.8 or later, 
2. use [````xeokit-gltf-to-xkt````](https://github.com/xeokit/xeokit-gltf-to-xkt) 0.5.0 or later, and
3. Run ````xeokit-gltf-to-xkt````'s ````gltf2xkt```` tool with the ````-f 6```` option, to generate ````XKT```` files that 
are able to use ````xeokit-sdk````'s double-precision geometry feature.
  
(3) is what actually activates xeokit's double-precision feature. If you omit that ````-f 6```` option, you'll be using single-precision.  

Find more information on xeokit's double-precision support in this blog article: http://xeokit.io/blog_full_precision_geometry.html.