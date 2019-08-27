### Sharing your conda environment with others
Distilled from [this guide](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#sharing-an-environment)

1. Open Anaconda Prompt 
      * [click Start > (begin typing "Anaconda Prompt") > Select/Click Anaconda Prompt]
1. (optionally) change the working directory to be where you want to save the new environment.yml file
      * > `cd C:\MyJupyterLabs\myenv\`
1. Activate the environment you want to export
      * > `conda activate myenv`  #-->(replace 'myenv' with the name of your environment)
	
1. Export the active environment to a new yml file (typical ways to designate where to export the file):
      * > `conda env export > environment.yml`   #-->(puts the new file in the current working directory)
      * > `conda env export > .\environment_data\environment.yml`   #-->(puts the file in a subdirectory called "environment_data" within the current working directory)
      * > `conda env export > ..\..\..\environment_data\environment.yml`   #-->(relative to the cwd, go up 3 levels, then into a directory)
      * > `conda env export > C:\MyJupyterLabs\environment_data\environment.yml`   #-->(use full absolute path)
	
1. Deactivate this environment
      * > `conda deactivate`

1. Share the newly created `environment.yml` with others (it's easy to import if they also use Anaconda-Navigator)

1. If there are any environment post-build commands (such as installing extensions for JupyterLab) put them in a simple text file named `postBuild` (no extension needed) hint: -- that's how sites like [My Binder](https://mybinder.org/) replicate your environment online when linked from GitHub). For example, to install **all** the extensions for using the **full** power of the entire Plotly family of libraries interactively inside of a browser with JupyterLab you might have a postBuild script file with the following commands:
      * > `set NODE_OPTIONS=--max-old-space-size=4096`
      * > `jupyter labextension install @jupyter-widgets/jupyterlab-manager@1.0 --no-build`
      * > `jupyter labextension install jupyterlab-plotly@1.1.0 --no-build`
      * > `jupyter labextension install plotlywidget@1.1.0 --no-build`
      * > `jupyter labextension install jupyterlab-chart-editor@1.2 --no-build`
      * > `jupyter lab build`
      * > `set NODE_OPTIONS=`