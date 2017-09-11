# Preliminary Steps

We took the DECaLs and HSC catalogs and compared their brightnesses, noting the outliers as problem areas for tractor. Below is a graph of the HSC catalog magnitude mapped against the difference between the DECaLs and HSC magnitudes. We examined the outliers above and below the 1 sigma cutoff. 

![](https://github.com/danecross/2DMassiveGalaxies/blob/master/Pasted%20image%20at%202017_08_22%2009_49%20AM.png)

***

# Examining Outliers

Following are a few examples of the outliers we're examining:

![Two Galaxies](https://github.com/danecross/2DMassiveGalaxies/blob/master/sigma_outliers/42032684557429810_compare.jpg)

This example shows that there are, in fact, two galaxies in close proximity to each other. Tractor has difficulty separating these two galaxies, and we need to account for this.


![edge](https://github.com/danecross/2DMassiveGalaxies/blob/master/sigma_outliers/43123546121065752_compare.jpg)

This is an example of a galaxy on the edge of the DECaLs observation, which is the reason for the difference between the results. 


***
# Working with Tractor

#### Prep
Tractor needs a few different files in order to work properly. Namely, the image data itself, the  significance data, images of ellipses around the objects in the image data, graph identifying point sources, and fits table cataloging all of the objects in the image, among others. The notebook "example_840" is a well commented example of how to get the files needed. In order to prepare more than one galaxy at a time, I made the "tractor_prep" notebook. The first two kernels explain the input/output specifications. 

#### Using tractor
'example_26_tractor' is a notebook that shows in detail how to create a tractor model. The image outputs are labeled. 