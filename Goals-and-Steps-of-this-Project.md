# Goals and Steps of this Project

We will be studying the light profiles of very massive galaxies. We want to answer several questions:
1. How do fluxes from the DeCALS survey compare with fluxes measured from deeper HSC imaging data?
2. If we apply Tractor (imaging fitting software) to HSC images, how can we model HSC galaxies using simple sums of de vaucouleurs (DeV) and exponential (EXP) galaxy profiles.

Make a new notebook for each step in this project.
Document progress with a new wiki page for each step.

## Step 1: Compare fluxes at the catalog level

Goal: take a catalog of galaxies with fluxes measured in HSC imaging and compare with fluxes measured in DECaLS imaging.

* Take a catalog of massive galaxies in HSC data with galaxy mass log(M*)>11.4 (provided by Song Huang).
* Take a catalog of galaxies from the DECaLS survey
* Match the two catalogs (this means find galaxies which have the same RA and DEC positions)
* Make a Figure that compares the fluxes of galaxies as a function of log(M*)

## Step 2: run the Tractor on HSC images

* Take a set of HSC image cutouts 
* Run the tractor using the default DECaLS settings on the postage stamps
* How different are the fluxes compared to the luminosities measured by Song?

## Step 2: run the Tractor on HSC images using Gaussians

* Take a set of HSC image cutouts 
* Run the tractor but using gaussians instead of DeV and EXP
* How different are the fluxes compared to the luminosities measured by Song?




 