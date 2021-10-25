# Introduction
Link to Github Epic [#251](https://github.com/equinor/webviz-subsurface-components/issues/251)

# Input data
## Layers
### Colormap and hillshading
- [x] The property map (both the colormap and hillshading layers) are encoded in a PNG, very similarly to [Mapbox Terrain RGB](https://docs.mapbox.com/help/getting-started/mapbox-data/#mapbox-terrain-rgb) or [Mapzen Terrain Tiles](https://github.com/tilezen/joerd/blob/master/docs/formats.md). The main difference is that the default parameters for encoding/decoding are not the same with Mapbox or Mapzen terrain data. (**TODO**: Add details)
  - Example: https://raw.githubusercontent.com/equinor/webviz-subsurface-components/master/react/src/demo/example-data/propertyMap.png
### Wells
- [x] Well trajectories are encoded in [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON) with the well name, color and MDs as extra properties. 
  - Example: https://raw.githubusercontent.com/equinor/webviz-subsurface-components/master/react/src/demo/example-data/volve_wells.json
- [x] Well logs are encoded in the [JSON Well Log Format](https://jsonwelllogformat.org/) with log curves data.
  - Example: https://raw.githubusercontent.com/equinor/webviz-subsurface-components/master/react/src/demo/example-data/volve_logs.json
### Faults
- [x] The faults polygon geometry is encoded in [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON), with fault name and color as extra properties.
  - Example: https://raw.githubusercontent.com/equinor/webviz-subsurface-components/master/react/src/demo/example-data/fault_polygons.geojson
### Pie Chart
- [x] Custom format for defining position, radius, fractions and properties of piecharts. In short, there is an array of pies, with position (x, y), radius (R) and a bunch of fractions. Each fraction has a value (0-100), and an index (idx) that is used to point to a property in the properties array. Each property will have a color ([r, g, b]) and a label.
  - Example: https://raw.githubusercontent.com/equinor/webviz-subsurface-components/master/react/src/demo/example-data/piechart.json
### Drawing
* [Nebula.GL](https://nebula.gl/) is used for the drawing layer, which in turn uses [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON) for the drawn elements.

### Reservoir
* User stories
  * Render grid cells
  * Render grid properties as colors
  * Render continuous and discrete parameters
  * Select which layer to render
     * Efficiently scroll through layers
  * Select a time instance of a property
     * Efficiently scroll through time instances
  * Select which property to render
  * Apply a color map to properties
  * Render LGR
  * Cell face transmissiblity (cell edge coloring)
  * Well completion property
  * Flow animation
    * Multiple phase animation 
  * General use cases (not specific to reservoir layer)
    * Select realization
      * Efficiently scroll through instances
    * Cursor readout
      * Position X, Y, Z
      * Position I, J, K
      * Property value
    * Scale bar (show screen distance in units)
    * Color legend

# Suggested milestones for map component
##  MS1 (similar features as Leaflet map component) 
- [x]  Property maps, drawing order, transparency
- [x]  Z layer shading, One light source position
- [x]  Well trajectories colored lines, line with specified with  
- [x]  Drawing Polylines (User edit)
- [x]  X,Y and property readout 


## MS2
- [x]  Well logs or completions color the trajectory (line), 
Drawing order supported, Discrete and scalar logs, color table support transparency 
* Depth thickmark (major, minor) with label on trajectory line or at angle 
* Well name and symbol placed at top, bottom, @MD 
- [x]  Pie charts for Production rates and other
- [x]  Well name, MD, TVD, X, Y readout

## MS3
* Realisation selector, avg, sum, etc as backend support (should be generic shared component)
* Color scale selector, editor (shared component)
* Backend map service (performance optimized support level of detail, tiling etc...)

## MS4
* Multiple log tracks, trajectory track 
* Fault polygons filled and hanging wall footwall symbols 
* Well name follow trajectory, printed every X MD meters, from MD to MD 
* Time selector for map as backend support
##MS5
* Display log tracks for near vertical wells, positioned @X,Y, From MD to MD, track scaling, Depth scaling 



# General Requirements for map component
* Layers (most (all?) layers should support tiling)
  - Color map based on a 2d array + a color scale
    - Manipulate the color scale on the frontend
    - Save the changed colorscale back to the backend (?)
    - Select from multiple 2d arrays as the source for coloring
  - Heightmap based on a 2d array (usually depth information)
    - Source data can be the same or different from the color map source
    - Dynamic: can modify light source parameters on the fly: position, intensity etc
  - Contours
    - Either precomputed on the backend or calculated on the fly on the frontend from elevation data (?)
    - LOD support: display more contours when you zoom in, less when you zoom out
    - Text on the contour lines (elevation step)
  - Symbols from position and symbol type (eg. wellheads)
    - Don't overlap when there's too many in one place
    - Text might be associated with symbols
    - Picking/selecting support
    - Styling (color, size, ...)
  - Text layer (text at position)
    - Don't overlap when there's too many in one place
    - Styling (color, size, font, ...)
  - Image layer (similar to symbols and text) to display an image as is on the map at a position
  - 2D geometry - polylines, polygons, circles etc (eg. well trajectories, faults etc)
    - Picking/selecting support
    - Support both zoom dependent and independent (?)
    - Styling (color, size, ...)
  - 3D geometry - arbitrary meshes positioned on the map (eg. faults) (?)
    - same as 2D geometry
  - Custom drawing - points, polylines, polygons, etc
    - Send selected information back to the backend
  - Charts at certain positions on the map, aggregating data (?)
    - Scatterplot, heatmap, column chart etc
  - Update/add/remove individual layers (guess this is handled by React/Redux state)?
* Interactivity
  - Synchronize zoom and position in multiple map components
  - Synchronize mouse cursor in multiple map components

# Technology choices

## Comparison between [Leaflet](https://leafletjs.com/) and [DeckGL](https://deck.gl/)
### Notes:
* The comparison is somewhat biased towards DeckGL since lately I've been looking more into it.
* It's not really comparing apples to apples since Leaflet is marketed as a library for interactive maps,
while DeckGL is marketed as a more generic layered data analysis platform with more features for map visualizations.
* Whichever technology we end up choosing, we will probably have to develop most of the layers ourselves anyway.

### [Leaflet](https://leafletjs.com/):
* Pros
  - MIT License
  - Already used in Equinor
  - More widely used
  - Loads of plugins, [listed on their website](https://leafletjs.com/plugins.html)  
    Though many of them are not actively developed
  - Easy to extend
* Cons
  - Not very active development  
    Last commit, on the 10th of Jan, the one before that on the 13th of December.
  - Based on HTML5/CSS, not WebGL  
    Can have WebGL Layers
  - No official react component
* Other notes
  - Not backed by a company, mainly supported by the community


### [DeckGL](https://deck.gl/):
* Pros
  - MIT License
  - Actively developed  
    16 commits on the 17th of Jan, another 16 on the 10th.
  - Based on WebGL
  - Officially supported React component
  - [JSON format for specifying maps](https://deck.gl/playground/)
  - Official Python bindings ([PyDeck](https://pydeck.gl/))
  - Easy to extend with custom layers
  - Better out-of-the-box support for 3D data
  - Layers for charts (scatterplots, heatmaps etc)
* Cons
  - Not a lot of plugins, no easy way or discovering plugins
  - Newer, so less used  
    This means fewer examples/answers/discussions
  - Although not dependent on MapBox, it is the best supported basemap provider.
* Other notes
  - Backed by Uber, part of the [Urban Computing Foundation](https://uc.foundation/)
  - Other related products made by Uber:
    - [luma.gl](https://luma.gl/)  
      > High-performance toolkit for WebGL-based data visualization.  
      Used by deck.gl
    - [loaders.gl](https://loaders.gl/)  
      > Loaders for BigData visualization  
      e.g. NPY, Arrow, GLTF etc.  
      Used by deck.gl
    - [nebula.gl](https://nebula.gl/)  
      > High-Performance, 3D-enabled GeoJSON editing deck.gl and React  
      Can be used with DeckGL for line and polygon editing
    - [kepler.gl](https://kepler.gl/)  
      > Geospatial analysis tool for large-scale data sets.  
      Uses deck.gl
  - There's some research paper on using DeckGL as a subsurface map visualization tool: https://ui.adsabs.harvard.edu/abs/2018EGUGA..2019060K/abstract



...
