# Links
To Repository: 
To input data format specification: 
To story board: 

# User stories
* As geoscientist I like to digitize an arbitrary cross section through the model, and also select a well trajectory that define the cross section
* As geoscientist I like to see the distribution of an ensemble Horizons and faults across above mentioned cross sections
* As geoscientist I like to see the Predicted Horizons across above mentioned cross sections
* As geoscientist I like to see the well markers and zone logs on cross section in order to validate the models 
* As geoscientist I like to see where the models do not fit to well markers or zonelogs 
* As geoscientist I like to see where the perforations are in the cross section for a well 
* As geoscientist I like to see a seismic cube in the background and/or a 3D grid parameter in the background for a given run/realization 

# Milestones: 
Assumptions:
* Intersection definition is done upfront in map component as polyline (series of X,Y) from a well trajectory or any other dataobject
* In a addition to Polyline there is z min z max 
* Intersection may consist partly by digitization anywhere on map by user and partly by selecting trajectories 


## MS1
* Investigate the use of Deck GL or use https://equinor.github.io/esv-intersection/storybook/master/?path=/story/complete-example--intersection
* Link the map digitization of intersection with intersection component 
Draw on intersection
* Depth line from ensemble of faulted or not faulted horizons with selected color
* Depth line with Prediction error shadow as dashed line for each Horizon (HUM in prediction mode output)
* Well markers as circles
* Zonelog 

## MS2
* Horizons for an ensemble (many runs/realizations) 
* Seismic cross section for one run/realization, with run selector 
* Grid properties with time slider for one run/realisation with run selector 
* MD thickmarks along well 

# MS3
* Grid properties shown between predicted depth Horizons 
* Cross section with two way time for Horizons and for wells (require Time depth table for trajectory)





