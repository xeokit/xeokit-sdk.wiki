> ***See also:***
> * [xeokit-bim-viewer](https://github.com/xeokit/xeokit-bim-viewer) - xeokit's bundled BIM viewer, the fastest way to deploy your BIM models to the Web
> * [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) - a quick guide to building your own custom BIM viewer

# Introduction

In this tutorial you'll learn how to convert your model from an IFC STEP file (either IFC2x3 or IFC4) to geometry and metadata files that can be efficiently loaded into [xeokit](http://xeokit.io), straight off the file system, without relying on cloud storage or a BIM model server. 

To view your model, you can then use [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/), which is the fastest way to get your model on the Web. To use that option, you just need to fork that repository, drop in your model, add some JSON to register it, and you're good to go.

Or, if you're building your custom viewer, you can plug it together yourself from xeokit SDK components and plugins, as described in [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline). 

# Contents

- [1. Creating an XKT Model](#1-creating-an-xkt-model)
  * [1.1. Download an IFC File](#11-download-an-ifc-file)
  * [1.2. Install CLI Tools](#12-install-cli-tools)
  * [1.3. Convert IFC to COLLADA](#13-convert-ifc-to-collada)
    + [1.3.1. Fixing Missing IfcSpaces](#131-fixing-missing-ifcspaces)
  * [1.4. Convert COLLADA to glTF](#14-convert-collada-to-gltf)
  * [1.5. Convert glTF to XKT](#15-convert-gltf-to-xkt)
- [2. Creating JSON IFC Metadata](#2-creating-json-ifc-metadata)
  * [2.1. Install CLI Tool](#21-install-cli-tool)
  * [2.2. Convert IFC to JSON Metadata](#22-convert-ifc-to-json-metadata)
- [3. Viewing the Model](#3-viewing-the-model)
- [4. Dealing with Precision Loss](#4-dealing-with-precision-loss)
  * [4.1. How Precision is Lost During Conversion](#41-how-precision-is-lost-during-conversion)
  * [4.2. IfcConvert Options to Mitigate Precision Loss](#42-ifcconvert-options-to-mitigate-precision-loss)
    + [4.2.1. IfcConvert --center-model](#421-ifcconvert---center-model)
    + [4.2.2. IfcConvert --site-local-placement](#422-ifcconvert---site-local-placement)
    + [4.2.3. IfcConvert --building-local-placement](#423-ifcconvert---building-local-placement)
  * [4.3. Another Possibility: Modify the IFC Files](#43-another-possibility--modify-the-ifc-files)
    + [4.3.1. A Python Script using IfcOpenShell](#431-a-python-script-using-ifcopenshell)
    + [4.3.2. IfcPatch](#432-ifcpatch)
- [Need Help?](#need-help-)


# 1. Creating an XKT Model

## 1.1. Download an IFC File

We'll use an IFC2x3 model from the [OTC Conference Center](http://openifcmodel.cs.auckland.ac.nz/Model/Details/301) dataset. Note that we could also use IFC4.

Note that, for this tutorial, we've renamed our IFC file to ````OTCConferenceCenter.ifc````, just to strip out the spaces in the filename and make it more readable.

## 1.2. Install CLI Tools

We'll use these CLI tools to transform the IFC file into an ````.XKT```` file:

* [ifcConvert](http://ifcopenshell.org/ifcconvert) (v0.6.0 or later) to convert IFC files to DAE
* [COLLADA2GLTF](https://github.com/KhronosGroup/COLLADA2GLTF) to convert DAE to glTF
* [xeokit-gltf-to-xkt](https://github.com/xeokit/xeokit-gltf-to-xkt) to convert glTF into XKT

We'll assume that these are installed relative to the current working directory. Make sure you get the latest versions.

## 1.3. Convert IFC to COLLADA

Convert the IFC file into a COLLADA file:

````bash
./IfcConvert --use-element-guids OTCConferenceCenter.ifc OTCConferenceCenter.dae
````

Note the ````use-element-guids```` option, which ensures that the IFC product IDs are preserved in the glTF.

### 1.3.1. Fixing Missing IfcSpaces

Sometimes ````IfcSpace```` elements may be missing in your converted model.  

````IfcConvert```` will exclude ````IfcSpace```` elements by default. Try running it with an ````--exclude=entities```` argument, to explicitly override that exclusion. Make sure that argument is the last argument on the command.

````bash
ifcconvert --use-element-guids OTCConferenceCenter.ifc OTCConferenceCenter.dae --exclude=entities IfcOpeningElement
````

## 1.4. Convert COLLADA to glTF

Then convert the COLLADA into a glTF 2.0 file:

````bash
./COLLADA2GLTF/build/COLLADA2GLTF-bin -i OTCConferenceCenter.dae -o OTCConferenceCenter.gltf
````

The glTF file will be a single text file with its geometry data embedded within it. 

## 1.5. Convert glTF to XKT

Now convert the glTF into an ```XKT``` file:

````bash
gltf2xkt.js -s OTCConferenceCenter.gltf -o OTCConferenceCenter.xkt
````
or
````bash
node gltf2xkt.js -s OTCConferenceCenter.gltf -o OTCConferenceCenter.xkt
````

Now we have the model geometry in a compact format that can be loaded efficiently into xeokit. Next, we'll create the JSON metadata file that we'll be loading alongside the XKT file. 

# 2. Creating JSON IFC Metadata

## 2.1. Install CLI Tool

Download and install [xeokit-metadata](https://github.com/bimspot/xeokit-metadata), which we'll use to extract the structural hierarchy of the building elements within an ````IFC```` file into xeokit's metadata format. Make sure you get the latest version.

## 2.2. Convert IFC to JSON Metadata

````bash
xeokit-metadata OTCConferenceCenter.ifc OTCConferenceCenter.json
````

# 3. Viewing the Model

Now we have an ````XKT```` file that describes the model geometry, along with a JSON file that specifies
metadata for it. 

At this point, as mentioned, we have two options for getting our BIM model on the Web:

1. deploy the model in a fork of [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/), xeokit's bundled IFC viewer, or
2. create our own viewer using xeokit components, as described in [Viewing BIM Models Offline](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-BIM-Models-Offline).

# 4. Dealing with Precision Loss

## 4.1. How Precision is Lost During Conversion 

[xokit-gktf-to-xkt 0.0.3](https://github.com/xeokit/xeokit-gltf-to-xkt) converts glTF models to xeokit's compressed binary ````.xkt```` format.

One of the ways that ````xeokit-gltf-to-xkt```` compresses models is to convert their 32-bit floating point 3D coordinates to 16-bit unsigned integers. It does this by performing additions and multiplications on the coordinates, to encode them into the 16-bit integer range. This is called *quantization*. As it does this, ````xeokit-gltf-to-xkt```` also creates a 4x4 matrix, called a *decode matrix*, that contains the additions and multiplications required to restore the integer coordinates back to their floating point values. The tool then stores the both the integer coordinates and the matrix in the ````.xkt```` file.

After loading the ````.xkt```` file, xeokit holds the coordinates in memory as integers, and uses that decode matrix to decompress them back to floats as required. This is one of the ways that xeokit is able to keep large models in memory.

There is always some loss of precision during the compression and decompression just mentioned, since a single-precision float has range ````[3.4E+38 .. +3.4E+38]```` and an unsigned 16-bit integer has the range ```[0..65535]```.    

When converting a large IFC model to XKT using ````IfcConvert```` and ````xeokit-gltf-to-xkt````, we tend to lose precision with models that are positioned far from the ```[0,0,0]``` origin. 

One particular IFC model used for testing, which lost precision during conversion, had the following World-space coordinate boundary:

```[xmin = 430710.53125, ymin = 28.549386978149414, zmin = -433773.8125, xmax = 430780.375, ymax = 66.45967864990234, zmax = -433688.71875]```

## 4.2. IfcConvert Options to Mitigate Precision Loss

````IfcConvert 0.6.0b0 (OCC 7.3.0)```` has several options that we can use to help mitigate precision loss when converting IFC files for use with xeokit.


### 4.2.1. IfcConvert --center-model

````IfcConvert's```` **````--center-model````** option centers the model coordinates by applying the center point of all placements as an offset. This works for OBJ and DAE output and can add several minutes to the processing time for large models.

````bash
./IfcConvert -v -y  --use-element-guids --center-model myModel.ifc myModel.dae
````

Our converted test model then had a World-space boundary of:

````[xmin = -35.109188079833984, ymin = -19.458112716674805, zmin = -42.70006561279297, xmax = 34.76447677612305, ymax = 18.45218276977539, zmax = 42.402835845947266]````

which is centered at:

````[x = -0.17235565185546875, y = -0.502964973449707, z = -12.123941421508789]````


After further converting the model with ````COLLADA2GLTF````, the ````xkt-gltf-to-xkt```` tool was then able to convert the model to ````.xkt```` with no visible loss of precision.

A problem with this option, however, is that multiple models, that comprise the same building or site, may no longer align correctly with each other. 

### 4.2.2. IfcConvert --site-local-placement

````IfcConvert's```` **````--site-local-placement````** option places elements locally in the ````IfcSite```` coordinate system, instead of placing them in the IFC global coordinates. This works for OBJ and DAE output.

````bash
./IfcConvert -v -y  --use-element-guids --site-local-placement myModel.ifc myModel.dae
````

Our converted test model then had a World-space boundary of:

````[xmin = -23.41419792175293, ymin = -0.4506129324436188, zmin = -27.24016571044922, xmax = 62.345672607421875, ymax = 37.45968246459961, zmax = 34.68933868408203]````

which is centered at:

````[x = -0.17235565185546875, y = -0.502964973449707, z = -12.123941421508789]````

The ````.xkt```` converted from this DAE also loaded into xeokit without visible loss of precision. If other models for the same site or building were also converted using ````--site-local-placement````, then they should all align correctly. 
 
### 4.2.3. IfcConvert --building-local-placement

````IfcConvert's```` **````--building-local-placement````** option places elements locally in the parent ````IfcBuilding```` coordinate system. This works for OBJ and DAE output.

````bash
./IfcConvert -v -y  --use-element-guids --building-local-placement myModel.ifc myModel.dae
````

For our test model, the resulting boundary also happened to be the same as for ````--site-local-placement```` in this case:

````[xmin = -23.41419792175293, ymin = -0.4506129324436188, zmin = -27.24016571044922, xmax = 62.345672607421875, ymax = 37.45968246459961, zmax = 34.68933868408203]````

which is centered at:

```` [x = 19.465737342834473, y = 18.504534766077995, z = 5.109758377075195]````

As before, the ````.xkt```` converted from this DAE also loaded into xeokit without visible loss of precision, and if other models for the same site or building were also converted using ````--building-local-placement````, then they should all align correctly as well.

## 4.3. Another Possibility: Modify the IFC Files

As mentioned, the ````IfcConvert```` ````--center-model````, ````--site-local-placement```` and ````--building-local-placement```` options incur some performance overhead.
 
Another possibility is to modify the IFC files themselves, to offset their coordinates. This would require some collective processing within your pipeline of the set of IFC files that comprise the site or building.

### 4.3.1. A Python Script using IfcOpenShell

The following Python script can be used to offset the coordinates within your IFC files. It requires [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell) and works by removing the ````ObjectPlacement```` of the model's ````IfcSite```` , which places the ````IfcSite```` at origin ````(0, 0, 0)````. 

This script is taken from https://github.com/IfcOpenShell/IfcOpenShell/issues/230.

````python
from __future__ import print_function
import ifcopenshell
import argparse


def ifc_site_at_origo(ifc_in, ifc_out):
    print("Opening {}...".format(ifc_in))
    ifc = ifcopenshell.open(ifc_in)
    site = ifc.by_type('IfcSite')[0]

    print("Modifying ObjectPlacement...")
    placement = site.ObjectPlacement.RelativePlacement
    placement.Axis.DirectionRatios = (0., 0., 1.) # Z
    placement.RefDirection.DirectionRatios = (1., 0., 0.) # X
    placement.Location.Coordinates = (0., 0., 0.) # origo

    print("Writing new file {}...".format(ifc_out))
    ifc.write(ifc_out)


if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description=('Strip away ObjectPlacement of IfcSite in an IFC:\n'
                     'Placing the IfcSite at origin (0, 0, 0) and with identity rotation'))
    parser.add_argument('--ifc-in', dest='ifc_in', required=True)
    parser.add_argument('--ifc-out', dest='ifc_out', required=True)
    args = parser.parse_args()
    ifc_site_at_origo(args.ifc_in, args.ifc_out)
````
   
### 4.3.2. IfcPatch

You can also use ````IfcPatch````, an open source Python script which is part of [````IfcOpenShell````](https://github.com/IfcOpenShell/IfcOpenShell), to move IFC geometry from global coordinates to local.

Run the script like this:

````bash
$ ifcpatch -i input.ifc -o output.ifc -r ResetAbsoluteCoordinates
````

````IfcPatch```` comes with a bunch or recipes, such as offsetting ````IfcBuildingStorey```` elevations, removing ````IfcSite```` representations etc.

Find more information on ````IfcPatch```` via this issue: https://forums.buildingsmart.org/t/tools-to-move-ifc-geometry-from-global-coordinates-to-local/2534                     
                                 
# Need Help?

Everything here is used in production, so we're confident that these tools can work for you.
 
Sometimes, however, users have benefited from a short consultation to get them started. 

[xeolabs](http://xeolabs.com) can help you with:

- Identifying issues in your IFC models 
- Optimizing your models for fast loading and rendering
- Setting up the model conversion tools
- Setting up a [xeokit-bim-viewer](https://xeokit.github.io/xeokit-bim-viewer/) with your models 
- Pointers on using the [xeokit SDK](http://xeokit.io) to build your custom solution
 
[Get in touch](http://xeolabs.com/contact/) if you could use a little help getting started. 