Welcome to the DIVA wiki!

## Getting Started with Anaconda/Miniconda
1. Download, install **either** Anaconda or Miniconda (but not both, as that may cause confusion and trouble)
  * (hint: for all links on GitHub, you can press CTRL + click to open in a new tab)
  * https://www.anaconda.com/download/ 
  * https://conda.io/miniconda.html
  * Notes: 
      * We'll be using Python 3.7
      * Be sure to get the correct installer for your computing environment: 32- or 64-bit installer for either Windows, macOS or Linux.
      * Make sure you have enough disk space: For Miniconda---400 MB disk space. For Anaconda---Minimum 3 GB disk space to download and install.
2. Open Anaconda Prompt terminal (same even if using Miniconda)
   * on Windows: [click Start > (begin typing "Anaconda Prompt") > Select/Click Anaconda Prompt]
3. Make sure all your Conda packages are up to date. In the terminal, run:
   * > `cd C:\path\to\your\anaconda_or_miniconda\directory`  (change directory to the anaconda directory)
   * > `conda update conda`  (updates the conda packages for the "base" environment)
4. Install the Graphical User Interface (GUI) for Conda. It's called Anaconda-Navigator:
   * > `conda install Anaconda-Navigator`