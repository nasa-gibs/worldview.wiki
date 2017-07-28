# Primary Goals
* Exploration of full-resolution daily, multi-day, and swath-based imagery
   * Map
       * High-resolution / swath-based imagery support (e.g. [ASTER L1T granules](https://lpdaac.usgs.gov/dataset_discovery/aster/aster_products_table/ast_l1t))
       * Virtual globe support for terrain and [data curtain](https://cesiumjs.org/demos/DataCurtains.html) rendering ([OpenLayers-Cesium integration](https://github.com/openlayers/ol3-cesium))
       * Client-side rendering and interrogation of vector-based layers (e.g., ocean currents, surface winds, fire points)
       * Support for external map sources (not through GIBS, e.g. add your own WMS layer)
       * Search box / gazetteer (aka "OMNI search" ability to search all things)
       * Align imagery at the anti-meridian/dateline so that one day is adjacent to the next day (**Complete - 30 March 2017!**)
   * Time handling
       * Play button / animation frame builder (**Complete - 31 October 2016! Check out the [Yosemite Rim Fire](http://go.nasa.gov/2f6JriU) or an [iceberg calving from Antarctica's Pine Island Glacier](http://go.nasa.gov/2f7fpOQ)**)
       * Provide a better way to represent layers of differing temporal ranges (e.g. Weekly, 8 Day, Monthly, 3 Month, Annual, Seasonal etc.)
       * Ability to present a temporal range of vector data (e.g. fire points over several days)
   * Product handling
       * Ability to toggle relevant units for a given product (e.g., degrees Celsius, Kelvin, Fahrenheit for temperature) and display tick marks [(#67)](https://github.com/nasa-gibs/worldview/issues/67)
       * Ability to display "invisible" data flags which exist within certain products [(#115)](https://github.com/nasa-gibs/worldview/issues/115)
 * Discovery
    * Display major historical natural events including events which have many dates (e.g. iceberg tracking, volcanic events)
* Comparison of imagery
    * Arbitrary A-B comparisons [(#107)](https://github.com/nasa-gibs/worldview/issues/107)
    * "Superview": a matrix of thumbnails comparing different layers across different time steps
* Download and lightweight analysis capabilities
    * Under-cursor "running data value" (**Complete - 30 March 2017!**)
    * Time series plots (something very similar implemented by [Snow Inspector](https://apps.hydroshare.org/apps/snow-inspector/)) (could be related to "running data value")

# Secondary Goals
* Save/share results
    * Ability to show preview of Worldview map when permalinks are shared (e.g., [Open Graph protocol](http://opengraphprotocol.org/) support)
    * In-app social capability to share with others (**Complete - [22 July 2017](https://github.com/nasa-gibs/worldview/releases/tag/1.5.0)**)
    * Ability to log in, save settings / bookmarks, etc. via Earthdata Login
    * Embedding / Worldview widget
    * Annotations for image capture (scale bar, legend, time stamp etc.) [(#207)](https://github.com/nasa-gibs/worldview/issues/207) and capturing across the dateline [(#239)](https://github.com/nasa-gibs/worldview/issues/239)
* Educate
    * Tutorials/guidance on how to use Worldview including "human readable" layer descriptions [(#65)](https://github.com/nasa-gibs/worldview/issues/65)
    * "Auto-play events" mode for use with NASA Hyperwall or kiosks [(#284)](https://github.com/nasa-gibs/worldview/issues/284)
    * "What's New / Featured" capability (**Complete - [16 May 2017](https://github.com/nasa-gibs/worldview/releases/tag/1.4.4)**)
    * Provide in-app spacecraft instrument status to make it clear when data is unavailable (**Complete - [16 May 2017](https://github.com/nasa-gibs/worldview/releases/tag/1.4.4)**)