# Directories

### "images put together"
This directory has a few examples of the galaxies we will be looking at in postage stamp form. Each image has three parts, the leftmost being the actual image of the galaxy, the middle being the pixels that are damaged beyond recovery, and the rightmost being the sigma error based on the overlap of the catalog records. 

This directory also includes the jupyter notebook I used to make the images, and the source images are in the "hsc_images" subdirectory.  

### "sigma_outliers"
This directory has images comparing the DECaLs and tractor images, the rightmost image representing the differences between them. This directory also has Dr. Song's code that puts together these images. 

### "tractor"
This directory has the "tractor_prep" python notebook, which preps objects to run through tractor. An example of how this code works can be seen under "example_840," which is basically a better commented version of "tractor_prep" without dealing with the file IO. 

"hsc_images" is the directory where all of the images are stored. There is info about how to organize the files in the "tractor_prep" header. 

# Files

### "_catalog_comparison.ipynb"
This is the code that creates the graph comparing the two catalogs, aka **final_graph.png**

### ".gitignore"
.gitignore is a handy tool provided by github that lets you exclude files that you don't want on your repo, whether it be because the file is too large, you have personal notes that don't need to be published, etc. You can see that I excluded catalogs, a few fits files that are accessible through dropbox, and a few personal notes. 

You can learn more about .gitignore files though the documentation [here](https://git-scm.com/docs/gitignore)
