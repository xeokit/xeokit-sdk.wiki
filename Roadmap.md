> ***See also:***
> * [Features](https://github.com/xeokit/xeokit-sdk/wiki/Features) - What xeokit can do so far.

[xeolabs](http://xeolabs.com) aims to support high-performance 3D model viewing in the browser through an open source toolkit built on ten years experience visualizing STEM on the Web. [xeokit's](http://xeokit.io) first priority is to load large models quickly and render them interactively, with the minimum memory footprint and best possible GPU performance.

### Completed goals

Core SDK with enough functionality to start building production apps.

- [x] [Support huge models](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/scene/PerformanceModel/PerformanceModel.js~PerformanceModel.html)
- [x] [Load glTF with IFC metadata](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)
- [x] [Save & load BCF viewpoints](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/BCFViewpointsPlugin/BCFViewpointsPlugin.js~BCFViewpointsPlugin.html)
- [x] [Feb 2019]  Release [v0.1.2-beta](https://github.com/xeokit/xeokit-sdk/releases)
- [x] [Annotations](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/AnnotationsPlugin/AnnotationsPlugin.js~AnnotationsPlugin.html)
- [x] [NavCube](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/NavCubePlugin/NavCubePlugin.js~NavCubePlugin.html)
- [x] [Editable cross sections](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html)
- [x] [March 2019]  Release [v0.2.0-beta](https://github.com/xeokit/xeokit-sdk/releases) 
- [x] [Distance measurement plugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/DistanceMeasurementsPlugin/DistanceMeasurementsPlugin.js~DistanceMeasurementsPlugin.html)
- [x] [Angle measurement plugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/AngleMeasurementsPlugin/AngleMeasurementsPlugin.js~AngleMeasurementsPlugin.html)
- [x] [Load optimized binary geometry format](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js~XKTLoaderPlugin.html), similar concept to AutoDesk Derivative Format
- [x] [Load from BIMServer v1.5.120](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/BIMServerLoaderPluginV2/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html) 
- [ ] Load from BIMServer v1.5.172
- [ ] 2D plan view navigation plugin
- [ ] WebVR plugin
- [ ] Shadows
- [ ] Solid cross sections
- [ ] Migrate to TypeScript

### Medium-term goals

Apply PBR capabilities to IFC, more integration.

- [ ] PBR materials from IFC
- [ ] Cesium 3D Tiles integration

### Long-term goals

Adapt to new Web technologies.

- [ ] Run on other Web 3D graphics APIs (eg. WebGPU)

## Resources

* [BIM Roadmap](https://github.com/xeolabs/xeokit-sdk/issues/5)
* [3D Renderer Roadmap](https://github.com/xeolabs/xeokit-sdk/issues/4)
* [Management Roadmap](https://github.com/xeolabs/xeokit-sdk/issues/7)