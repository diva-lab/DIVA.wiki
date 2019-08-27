### Setting up your DIVA environment using Anaconda-Navigator
1. Open the Anaconda-Navigator Application
   * on Windows: [click Start > (begin typing "Anaconda Navigator") > Select/Click Anaconda Navigator]
   * (Notice that you default open to the "base" environment)
1. Create a new `environment` for Data & Information Visualization for Analytics (`DIVA`)
   * Click on `Environments` (left side menu)
   * Click on `[+] Create` (bottom of Environments list pane)
   * Type `DIVA` into the Name text field
   * Select (check) the box for `Python` (select the option for `3.7` version) 
   * Select (check) the box for `R` (select `r` as the distribution, because [MRO packages are **no longer being updated** as of 2019](https://docs.anaconda.com/anaconda/user-guide/tasks/using-mro/))
   * Click `Create`, and let it build (takes a few minutes)
1. Install packages for Pandas, JupyterLab, Nodejs, npm, and plotly -- and also the JupyterLab extension for plotly
   * On the `DIVA` environment, click the arrow [ `▶` ], then click `Open Terminal`
   * > `conda install pandas jupyterlab "nodejs<10"`
   * > `conda install plotly`
   * > `jupyter labextension install @jupyterlab/plotly-extension` (note: when you add new JupyterLab extensions via the terminal command prompt, you will typically need to restart JupyterLab for the extension to take effect. Alternatively, you can use the [Extension Manager in JupyterLab](https://jupyterlab.readthedocs.io/en/stable/user/extensions.html#using-the-extension-manager), rather than the terminal prompt.)
   * Troubleshooting Figure Display Errors might be related to version numbers being updated since this page was written... check [Plotly.py GitHub](https://github.com/plotly/plotly.py#installation) for the most up-to-date version compatibility for Plotly (conda packages as well as JupyterLab extensions for in-browser interactivity).
1. Ensure a compliant browser opens by default for JupyterLab (I use Google Chrome... it works very well)
   * > `jupyter notebook --generate-config` (take note of where the configuation file gets stored)
   * Find and open the '`jupyter_notebook_config.py`' in the newly generated .jupyter directory 
   * Change line ~99 to tell Jupyter to open by default in Chrome (or another compliant browser such as Firefox) 
      * Note: if Chrome or Firefox are set as the default browser on your computer (e.g., within the browser settings), then you are already good to go, and the step below is optional.
      * > ~~#~~ (uncomment line ~99) `c.NotebookApp.browser = 'C:/Program Files (x86)/Google/Chrome/Application/chrome.exe %s'`  <-- replace with the path (on your computer) to your browser of choice
   * Change line ~261 to tell Jupyter what the top level directory of your JupyterLab projects will be (note: inside of J-Lab in your browser, this will restrict access for security reasons)
      * Note: JupyterLab defaults to restricting top level access to your home directory -- if that is fine for you (e.g., you plan to only ever save JupyterLab projects files in your home folder or in a sub-directory of your home folder), then the next step is optional.
      * > ~~#~~ (uncomment line ~261) `c.NotebookApp.notebook_dir = 'C:/miniconda3/MyJupyterLabs/'`  <-- replace with the path (on your computer) to the top level directory for where you want JupyterLabs to be stored