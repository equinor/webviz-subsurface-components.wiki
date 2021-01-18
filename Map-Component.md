# Introduction
Epic [#251](https://github.com/equinor/webviz-subsurface-components/issues/251)

# Requirements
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
* ...

...
