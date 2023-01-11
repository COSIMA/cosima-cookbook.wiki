# What is the COSIMA Cookbook anyway?

The COSIMA Cookbook is a way to access COSIMA data using convenient and easy to use functions.

**IT IS SUPPOSED TO BE EASY!**

How easy? This easy:
```python
import cosima_cookbook as cc
session = cc.database.create_session()
u = cc.querying.getvar('1deg_jra55_iaf_omip2_cycle6' ,'u', session)
```

After those 3 commands the variable `u` should contain a dataset of zonal velocities for the cycle6 of the 1 degree OMIP run forced with the JRA55-do atmospheric reanalysis product.

# How do I do this cool stuff?

Ok, so I said it was easy, but there are always tedious technical details that tend to trip people up.

To help with this there is a COSIMA-recipes repository with lots of cool and useful information on how to get up and running, find the data you want to load and then help with writing your excellent scientific analyses.

Follow these steps:

1. Running a Jupyter Notebook on NCI systems: Read the [NCI Guide to use ARE](https://opus.nci.org.au/display/Help/3.+JupyterLab+App). LINK TO WIKI OR OTHER DOC EXPLAINING EXACTLY HOW TO CONFIGURE ARE FOR hh5 AND /g/data MOUNTS ETC

2. Learning more about how to use the COSIMA Cookbook: Read and follow the instructions in the ["How to use the COSIMA Cookbook" tutorial](https://cosima-recipes.readthedocs.io/en/latest/tutorials/COSIMA_CookBook_Tutorial.html#gallery-tutorials-cosima-cookbook-tutorial-ipynb)

3. Finding the data you want to analyse: Read and follow the instructions in the ["Exploring the COSIMA Cookbook" tutorial](https://cosima-recipes.readthedocs.io/en/latest/tutorials/Using_Explorer_tools.html#gallery-tutorials-using-explorer-tools-ipynb)

4. Do more in-depth analysis: browse the [COSIMA Recipes Documented Examples](https://cosima-recipes.readthedocs.io/en/latest/documented_examples/index.html)

# Trouble-shooting

If you are finding it hard that might due to for a number of reasons:
- we've not explained it very well
- the docs are out of date
- you've hit a weird corner case 
- there is a bug
- you're doing something wrong

