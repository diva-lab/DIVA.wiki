### Setting up your DIVA environment using Anaconda-Navigator
1. Open the Anaconda-Navigator Application
   * on Windows: [click Start > (begin typing "Anaconda Navigator") > Select/Click Anaconda Navigator]
   * (Notice that you default open to the "base" environment)
1. Create a new `environment` for Data & Information Visualization and Analysis (`DIVA`)
   * Click on `Environments` (left side menu)
   * Click on `[+] Create` (bottom of Environments list pane)
   * Type `DIVA` into the Name text field
   * Select (check) the box for `Python` (select the option for `3.7` version) 
   * Select (check) the box for `R` (select `r` as the distribution)([MRO packages are **no longer being updated** as of 2019](https://docs.anaconda.com/anaconda/user-guide/tasks/using-mro/))
   * Click `Create`, and let it build (takes a few minutes)
1. Install packages for Pandas, JupyterLab, Nodejs, npm, and plotly
   * On the `DIVA` environment, click the arrow [ `▶` ], then click `Open Terminal`
   * > `conda install pandas jupyterlab "nodejs<10"`
   * > `npm install npm`
   * > `conda install plotly`
   * > `jupyter labextension install @jupyterlab/plotly-extension`