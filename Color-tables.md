# Color table use cases

- [ ] Show discrete/continuous color legends for
  - [ ] Well log data
  - [ ] Surface properties
  - [ ] Grid properties including blocked well grid values

- [ ] Apply color table to specific layers
  - [ ] Only show color legend for visualized layers

- [ ] Use (read-only) library of stock color tables
  - [ ] Geological and geophysical domains RMS color table, Epos color table 
  - [ ] Other (eg. d3 library)

Color table features: 
- [ ] Allow variable number of colors (eg. 3 colors for seismic)

- [ ] Use different sampling methods
  - [ ] Sample with breakpoints (eg. narrow bands)
  - [ ] Logarithmic
  - [ ] Nearest (eg. contours)
  - [ ] Continuous/discrete
  - [ ] Scalar data Range (often termed min, max)
  - [ ] Dynamic sampling according to the distribution of data (ref Dashboard)

- [ ] Create custom color tables
  - [ ] Customize color scale (ie. add, delete, change color )
  - [ ] Edit, delete, create breakpoints
  - [ ] Copy and modify existing color scale
  - [ ] Change sampling of color table
  - [ ] Pick color from screen

- [ ] Mapping from scalar data to color 
  - [ ] Scalar data Range (often termed min, max)
  - [ ] UNDEF or NaN (Not a Number) will be no color (transparent) 

- [ ] Mapping from discrete data to color can be done in two ways. 
By the index of discrete data (like RMS) (Not all discrete data have index an therefor is a complexity)
By the name or label of discrete data, may be a better method since matching on name is more robust.

- [ ] Transparency (what is the complexity needed)
  - [ ] Simple transparency, on transparency for all colors 
  - [ ] Alternatively transparency varying linearly according to user defined points along colors (like RMS seismic color and transparency)

- [ ] Schema for color tables format

# Color table selector / editor design

![Color table selector / editor](https://github.com/hkfb/webviz-subsurface-components/blob/bfe349c5aef1bf2b835b7158467c760d576e59a6/doc/color_tables.drawio.svg)