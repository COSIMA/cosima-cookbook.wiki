The NCI provides the ability for users to start their own JupyterLab sessions on Gadi compute nodes via a web-based graphical interface called the Australian Research Environment (ARE). NCI documentation on the ARE JupyterLab app can be found [here](https://opus.nci.org.au/display/Help/3.+JupyterLab+App). Below we describe how to get started using the JupyterLab app with the COSIMA cookbook and recipes.

# Connect Gadi to your GitHub account
The first step is to connect your Gadi account to your GitHub account using SSH authentication. GitHub has a very detailed and easy to follow guide on how to do this [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh). Remember, that the SSH keys must be created in Gadi (NOT your local machine).

Also note that when you test your connection between Gadi and GitHub, you may get a connection error if you are doing this from an ARE session. If this happens, access Gadi from your local machine via ssh, PuTTY, Cygwin or similar.

# Clone the cosima-recipes repo

If you wish to use the COSIMA recipes, you will first need to clone the [cosima-recipes Github repo](https://github.com/COSIMA/cosima-recipes) to a location that will be accessible from your JupyterLab session. ARE apps can access `/scratch` and `$HOME`, but it is a good idea to use a project directory on `/g/data/` that you have access to, .e.g.:

```bash
cd /g/data/<your_project>/<your_username>
git clone https://github.com/COSIMA/cosima-recipes.git 
```

Remember the name of the project you use here, as we’ll need to make sure later on that your JupyterLab session can access this location.

# Configure your JupyterLab session

After [logging in to the ARE using your NCI credentials](https://are.nci.org.au/) and clicking the JupyterLab icon, you’ll arrive at a page to configure your JupyterLab session. Many of the configuration options are self-explanatory, but a few must be set carefully to ensure the right resources, directories and environment are available to use the COSIMA cookbook and recipes.

## Choosing the queue and compute size

The right choice of queue and compute size depend on the work you want to do and how you want to do it. 

The `normalbw` queue incurs the smallest cost, so start with this if you’re unsure - it should be appropriate for most tasks. If you’re not planning on using dask, you don’t know what dask is, or you just want to use a local dask cluster then Small, Medium and Large compute sizes are a good starting point for processing 1 deg, 0.25 deg and 0.1 deg COSIMA outputs respectively. It’s also possible to start a dynamic dask cluster from within your JupyterLab session using the `dask-jobqueue` library, which may mean you only need to request modest resources for your JupyterLab session. Documentation describing different ways to set up a dask cluster on the ARE can be found [here](https://opus.nci.org.au/display/DAE/Setting+up+a+Dask+cluster+on+the+NCI+ARE).

## Setting the storage flags

Your JupyterLab session will need to have access to a number of `/g/data` project directories to use the COSIMA cookbook and recipes:

- `/g/data/ik11`, `/g/data/cj50` and `/g/data/jk72`, which contain databases and data used by the COSIMA cookbook and recipes.
- `/g/data/hh5` which contains an environment with the `cosima-cookbook` Python library and dependencies.
- The location of your cloned cosima-recipes repo.

Specify these directories by putting `gdata/ik11+gdata/cj50+gdata/jk72+gdata/hh5+gdata/<your_project>` in the “Storage” dropdown and changing `<your_project>` to match the location of your cosima-recipes repo. 

<img width="610" alt="Storage" src="https://user-images.githubusercontent.com/42455466/212197979-dc00194a-d2db-4ea8-8654-c33d1dfa996e.png">

## Setting the environment

We need to make sure that the `cosima-cookbook` library is installed in our JupyterLab session. CLEX CMS maintain an Anaconda Python environment at NCI that includes `cosima-cookbook` along with a wide variety of climate- and weather-related libraries. You can activate this environment within your JupyterLab session using the "Advanced options" to set the module directory to `/g/data/hh5/public/modules` and use the module `conda/analysis3` as shown below.

![Screen Shot 2023-01-23 at 9 19 26 am](https://user-images.githubusercontent.com/42455466/213943365-7fc2fc10-9383-4f70-84f0-137f8762e60d.png)

# Have fun with the COSIMA cookbook in JupyterLab

You’re now ready to start your JupyterLab session. Hit the “Launch” button at the bottom of the page to submit your JupyterLab job to the Gadi queue. You’ll be taken to a page listing your ARE interactive sessions. When you first submit your job, its status will show “Queued”, indicating that the job is sitting in the queue waiting to be run. After some time, the status will change to “Starting” and then “Running” as shown below. The time taken for the job to start running depends on which queue you chose, how many other people are using that queue, and what compute size you chose.

<img width="925" alt="App" src="https://user-images.githubusercontent.com/42455466/212198226-e30f790f-d4dc-440f-a9aa-62932c1ea291.png">

Once your job is running, click “Open JupyterLab” to open your JupyterLab session in a new tab of your web browser. From within your JupyterLab session you can use the navigation panel on the left-hand side to navigate to your cosima-recipes repo and start having fun!

<img width="580" alt="JupyterLab" src="https://user-images.githubusercontent.com/42455466/212198253-bf1fae84-e4ae-4ba5-a298-3076c05060ae.png">

Once you’ve finished your work, go back to the web browser tab listing your ARE interactive sessions and click “Delete” for the JupyterLab session.

