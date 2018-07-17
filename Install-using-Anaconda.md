We offer an installation for anaconda users under linux-64 or osx-64.
Support for Windows is not available yet.

https://anaconda.org/PCMDI/pcmdi_metrics/files

## All Platforms System Requirements
  * Install the [Anaconda for Python 2.7](https://www.continuum.io/downloads) package (we recommend installing this for each user)
  * Make sure anaconda is in your PATH (assuming anaconda is installed in ${HOME}/anaconda
      * `export PATH=${HOME}/anaconda/bin:${PATH}` # for [ba]sh
      * `setenv PATH ${HOME}/anaconda/bin:${PATH}` # for [t]csh

Make sure you have no environment variables set from an old UV-CDAT installation in your `PATH`/`PYTHONPATH`,`LD_LIBRARY_PATH` etc

## Bypassing firewalls
If your institution has tight ssl certificate/security issues try:
  * `conda config --set ssl_verify False`
  * `binstar config --set ssl_verify False`

## Installing the PCMDI Metrics Package (PMP)
Using the conda package manager, you can install the PCMDI Metrics package from the PCMDI conda channel, and from an environment containing uvcdat.
  * `source activate [YOUR_UVCDAT_ENABLED_CONDA_ENVIRONMENT]`
  * `conda install pcmdi_metrics -c conda-forge -c cdat -c pcmdi`

If you don't have an Anaconda environment, use one of these [meta.yml](https://github.com/PCMDI/pcmdi_metrics/tree/master/recipes/conda-envs) files to do so. This will install the PCMDI Metrics Package in that environment as well.
* `conda env create -f pmp-1.1.2.yml`
## Creating a custom conda environment (optional and a little bit advanced)
### Getting the latest major release
  * `conda create -n [YOUR_ENV_NAME_HERE] -c conda-forge -c pcmdi -c cdat pcmdi_metrics cdat`

### Getting the latest nightly of PMP and CDAT
  * ```conda create -n  -c cdat/label/nightly -c conda-forge -c cdat -c pcmdi cdat pcmdi_metrics```
  * ```conda create -n [YOUR_ENV_NAME_HERE] -c cdat/label/nightly -c conda-forge -c cdat -c pcmdi/label/nightly -c pcmdi cdat pcmdi_metrics```
  * `source activate [YOUR_ENV_NAME_HERE]`
  * `source activate [YOUR_ENV_NAME_HERE]`

To learn more about conda environments see: http://conda.pydata.org/docs/using/envs.html