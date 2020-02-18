> ***See also:***
> * [Roadmap](https://github.com/xeokit/xeokit-sdk/wiki/Roadmap) - where we are going

![](http://xeokit.io/img/computer-planview.png)

The xeogl-sdk [Viewer](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/Viewer.js~Viewer.html) can be extended via a library of bundled plugins.

So far, we have the following plugins:

| Plugin | Description | Demo | API Docs | User Guide |
|:--------------------------- | :------------- | :-------- | :-------- | :------- |
|AngleMeasurementsPlugin       | Interactively measures angles | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#measurements_angle_createWithMouse) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/AngleMeasurementsPlugin/AngleMeasurementsPlugin.js~AngleMeasurementsPlugin.html) | |
|AnnotationsPlugin       | Pins 3D labels on your models | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#annotations_hoverShowLabels) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/AnnotationsPlugin/AnnotationsPlugin.js~AnnotationsPlugin.html) | |
| AxisGizmoPlugin       | Shows the coordinate system axis | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#gizmos_AxisGizmoPlugin) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/AxisGizmoPlugin/AxisGizmoPlugin.js~AxisGizmoPlugin.html) | |
| BCFViewPointsPlugin   | Saves and loads BCF viewpoints | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#BCF_LoadViewpoint) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/BCFViewpointsPlugin/BCFViewpointsPlugin.js~BCFViewpointsPlugin.html) | [Guide](https://github.com/xeokit/xeokit-sdk/wiki/BCF-Viewpoints) |
| BIMServerLoaderPlugin | Loads models from BIMServer | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#BIMServer_Schependomlaan) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html) | [Guide](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-Models-from-BIMServer) |
| DistanceMeasurementsPlugin       | Interactively measures distances | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#measurements_distance_createWithMouse) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/DistanceMeasurementsPlugin/DistanceMeasurementsPlugin.js~DistanceMeasurementsPlugin.html) | |
| GLTFLoaderPlugin      | Loads models from glTF, with accompanying IFC metadata| [Demo](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_glTF_OTCConferenceCenter) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html) | [Guide](https://github.com/xeokit/xeokit-sdk/wiki/Importing-Models) |
| XKTLoaderPlugin      | Loads models from a compact binary format, with accompanying IFC metadata| [Demo](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_XKT_OTCConferenceCenter) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js~XKTLoaderPlugin.html) |  |
| OBJLoaderPlugin       | Loads models from OBJ | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#loading_OBJ_SportsCar) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js~OBJLoaderPlugin.html) | [Guide](https://github.com/xeokit/xeokit-sdk/wiki/Importing-Models) |
| NavCubePlugin   | Camera navigation cube | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#gizmos_NavCubePlugin) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/NavCubePlugin/NavCubePlugin.js~NavCubePlugin.html) |  |
| StoreyViewsPlugin       | Creates plan views of IFC building models | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#storeyViews_StoreyViewsPlugin_recipe2) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/StoreyViewsPlugin/StoreyViewsPlugin.js~StoreyViewsPlugin.html) |  |
| SectionPlanesPlugin   | Cross-section planes | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#gizmos_SectionPlanesPlugin) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html) | [Guide](https://github.com/xeokit/xeokit-sdk/wiki/Section-Planes) |
| STLLoaderPlugin       | Loads models from STL | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#loading_STL_SpurGear) |  [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/STLLoaderPlugin/STLLoaderPlugin.js~STLLoaderPlugin.html) | [Guide](https://github.com/xeokit/xeokit-sdk/wiki/Importing-Models) |
| TreeViewPlugin       | Creates an HTML tree view of IFC model elements | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#TreeViewPlugin_Containment) | [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/TreeViewPlugin/TreeViewPlugin.js~TreeViewPlugin.html) |  |
| XML3DLoaderPlugin     | Loads models from 3DXML | [Demo](https://xeokit.github.io/xeokit-sdk/examples/#loading_3DXML_Widget) |  [Docs](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XML3DLoaderPlugin/XML3DLoaderPlugin.js~XML3DLoaderPlugin.html) | [Guide](https://github.com/xeokit/xeokit-sdk/wiki/Importing-Models) |

Have a suggestion for a new plugin? Please let us know via the [issue tracker](https://github.com/xeolabs/xeokit-sdk/issues).


