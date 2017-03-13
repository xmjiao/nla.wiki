# Setup Jupyter Notebook for Octave

In this class, we will use [Jupyter Notebooks](http://jupyter.org/) for the lecture notes and use [GNU Octave](http://octave.org) to demonstrate the algorithms within the Notebooks. One easy way to use the Notebooks is to render them directly in Github and then copy-and-paste the statements into MATLAB to run. However, it may be much more convenient if you set up Jupyter Notebook to work with Octave. The following instruction explains how to do it for Windows, Mac, and Linux.

## Set up Octave Kernel for Jupyter on Windows
 1. Download and install Anaconda for your platform. You can find the binary installer at <https://www.continuum.io/downloads>

 2. Download and install GNU Octave for your platform. You can find the binary installer at <https://ftp.gnu.org/gnu/octave/windows/>. Make a note about where you installed Octave. The default path is probably  `C:\Octave\Octave-4.2.0`. Add its bin subdirectory (`C:\Octave\Octave-4.2.0\bin`) to the system path by following the tips at <http://www.computerhope.com/issues/ch000549.htm>

 3. Run the following commands in Anaconda Prompt:
 ```
    conda install -c conda-forge octave_kernel
    python -m octave_kernel.install
 ```

 4. Now you can run Jupyter Notebook with the Octave Kernel using the command `jupyter-notebook`.

## Set up Octave Kernel for Jupyter on Mac OS X
 1. Download and install Anaconda for your platform. You can find the binary installer at https://www.continuum.io/downloads 

 2. Install Octave by following the instructions at http://wiki.octave.org/Octave_for_MacOS_X. For example, to use MacPorts:

    a. Install MacPorts by following instructions at https://www.macports.org/install.php

    b. Install Octave with MacPorts by running the following command in the Terminal
	```sudo port install octave```

 3. Run the following commands in a terminal:
   ```
	conda install -c conda-forge octave_kernel
	python -m octave_kernel.install
   ```

 4. Now you can Jupyter Notebook with the Octave kernel using the command `jupyter-notebook`.

## Set up Octave Kernel for Jupyter on Linux

Octave is distributed with many Linux distributions. Suppose you use Ubuntu:
 1. Download and install Anaconda for your platform. You can find the binary installer at https://www.continuum.io/downloads 

 2. Install Octave by running the following command in a terminal
	```sudo apt-get install octave```

 3. Run the following commands in a terminal:
    ```
	conda install -c conda-forge octave_kernel
	python -m octave_kernel.install
    ````

 4. Now you can Jupyter Notebook with the Octave kernel using the command `jupyter-notebook`.

