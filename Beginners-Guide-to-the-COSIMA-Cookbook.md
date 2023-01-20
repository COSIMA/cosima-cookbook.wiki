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

## Prerequisites

1. An account at NCI: see the [NCI documentation for creating an account](https://opus.nci.org.au/display/Help/How+to+create+an+NCI+user+account) if you don't have one. Note you will need to join a project with a compute allocation. If you don't know what project is appropriate you will need to seek help from your local group or IT support, and if that isn't available see [Trouble-Shooting](#trouble-shooting) below

2. Connect to required projects: there are a number of projects that are required to access the Cookbook, the databases and the data that is indexed by the databases. The required projects are `ik11`, `cj50`, `jk72` and `hh5`. See [NCI documentation for how to connect to a project](https://opus.nci.org.au/display/Help/How+to+connect+to+a+project).

To help with this there is a COSIMA-recipes repository with lots of cool and useful information on how to get up and running, find the data you want to load and then help with writing your excellent scientific analyses.

## Running COSIMA Recipes at NCI

Follow these steps:

1. Running a Jupyter Notebook on NCI systems: Read the [NCI Guide to use ARE](https://opus.nci.org.au/display/Help/3.+JupyterLab+App) and the guide to [configuring the ARE JupyterLab app for the COSIMA cookbook and recipes](https://github.com/COSIMA/cosima-cookbook/wiki/How-to-use-COSIMA-Cookbook-on-the-ARE-@-NCI)

2. Learning more about how to use the COSIMA Cookbook: Read and follow the instructions in the ["How to use the COSIMA Cookbook" tutorial](https://cosima-recipes.readthedocs.io/en/latest/tutorials/COSIMA_CookBook_Tutorial.html#gallery-tutorials-cosima-cookbook-tutorial-ipynb)

3. Finding the data you want to analyse: Read and follow the instructions in the ["Exploring the COSIMA Cookbook" tutorial](https://cosima-recipes.readthedocs.io/en/latest/tutorials/Using_Explorer_tools.html#gallery-tutorials-using-explorer-tools-ipynb). There's also an overview of ACCESS-OM2 control runs [here](https://forum.access-hive.org.au/t/access-om2-control-runs/258) and extra details on the 0.1° IAF runs [here](http://cosima.org.au/index.php/2020/07/29/data-available-0-1-1958-2018-access-om2-iaf-run/).

4. Do more in-depth analysis: browse the [COSIMA Recipes Documented Examples](https://cosima-recipes.readthedocs.io/en/latest/documented_examples/index.html)

# Trouble-shooting

If you are finding it hard that might due to for a number of reasons:
- we've not explained it very well
- the docs are out of date
- you've hit a weird corner case 
- there is a bug
- you're doing something wrong

You can check if you've hit a known bug, or a corner case that is not well documented by searching for your error in [the issues](https://github.com/COSIMA/cosima-cookbook/issues). Best to include open **and** closed issues, as your problem might not have been fixed correctly, or the bug resurfaced under different circumstances. You can also search the [ACCESS-Hive Forum](https://forum.access-hive.org.au) in case a similar bug or problem has been referenced, and solved, there.

Note that most of the reasons above *are not your fault*, and we certainly want to make sure bugs are fixed, or out of date or insufficiently clear documentation is fixed.

## How can you get help if you do have problems and can't find a solution yourself?

- Create an issue in the COSIMA Cookbook repository, or the COSIMA Recipes repository if the issue seems to be specific to a single COSIMA Recipe notebook
- Create a topic on the [ACCESS-Hive Forum](https://forum.access-hive.org.au). Either in the [COSIMA](https://forum.access-hive.org.au/c/cosima/29) or [Technical](https://forum.access-hive.org.au/c/technical/27) categories, depending on the nature of your problem.

# How can I contribute?

I am glad you asked! There is a How to Contribute Guide (or will be INSERT LINK!!)
