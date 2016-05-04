GETTING STARTED
----------------

Installation requirements and instructions are available at: https://github.com/PCMDI/pcmdi_metrics/wiki/Install

Some installation support for modeling groups participating in CMIP is available via pcmdi-metrics@llnl.gov

Once the package has been successfully installed, the user needs to configure his/her environment to run the package with one of the following two commands, depending on their shell environment (BASH/TCSH/CSH):

```> source {install_prefix}/bin/setup_runtime.sh``` **BASH**

or

```> source {install_prefix}/bin/setup_runtime.csh``` **TCSH/CSH**

**NOTE:  The environment must be set for every window where the metrics package is executed.**

Once the environment is set up, some basic examples of the package can be run to get a feel for how the package works. 

```> pcmdi_metrics_driver.py -p {install_prefix}/test/basic_test_parameters_file.py```

This will have produced some test results in tos_2.5x2.5_esmf_linear_metrics.json which can be compared with expected results: 

```> diff {install_prefix}/test/pcmdi/installationTest/tos_2.5x2.5_esmf_linear_metrics.json.good pcmdi_install_test_results/metrics_results/installationTest/tos_2.5x2.5_esmf_linear_metrics.json```

Once everything is ok, you can safely remove the temporary directory

```> rm -rf {install_prefix}/tmp```


USER GUIDE PMP v1.1
-------------------
(last updated April 29, 2016)

**Overview**

The PMP uses the Python programming language and the Ultrascale Visualization Climate Data Analysis Tools (UV-CDAT), a powerful software tool kit that provides cutting-edge climate diagnostic and visualization capabilities.  It can be set up for users unfamiliar with Python and UV-CDAT to test their own models with some help from the PMP developers (pcmdi-metrics@llnl.gov).  However, users with a little Python experience will have access to a wide range of analysis capabilities and more readily be able to adapt the PMP functions for their own purposes.   Users of the current release (v1.1) will need to contact the PMP developers (pcmdi-metrics@llnl.gov) to get started, obtain access to the PMP observational database, and set up the package for their application.

The primary functionality of the PMP v1.1 is to compute a wide range of climatological statistics and relate them to the CMIP multi-model ensemble.   Well-established ENSO statistics are in a development repository that will soon be merged with the master repository.   Modeling groups already routinely generate many of the calculations offered in v1.1, so what does the PMP offer?   It will enable modelers to quickly compare their simulations with all the other models in the CMIP database.   A critical design constraint of the PMP is that it is closely aligned with the data standards and conventions of CMIP.   Coupled with the capabilities of UV-CDAT, this offers a powerful and extensible analysis framework that can be readily extendable and will serve as a basis for systematic characterization of all CMIP DECK and historical simulations.

**Usage**

Steps to start using the v.1.1 package include:

* Install the PMP and obtain the PMP observational database from the PMP development team.

* Ensure your simulation output is structured similar to CMIP

* Prepare a test input parameter file to read input model data and observations, identify which variables to test, and where to output the results.

* When step 3 is successfully executed, summary statistics are produced and output as JSON files (http://www.json.org/) like those used for organizing CMIP6 data tables.

* The output (JSON files) can be used to produce plots that compare their models with observations and other CMIP simulations, either with the user’s preferred plotting tools or those provided with the PMP.

The key to being able to operate the PMP is that all climate model output must closely match the data conventions of CMIP.   If a model’s output was processed with [CMOR](https://github.com/PCMDI/cmor), it will almost certainly be readably by the PMP.   Without this, there are a number of technical details a user will have to be cognizant of to ensure their data can be read by the PMP.   There is some flexibility; with a little work it is possible for a user to keep their own variable names and units.    The primary analysis in the PMP v1.1 is on the climatological annual cycle, and it is currently assumed a user already routinely computes these (code for this will be provided in v1.2).   It is expected that the 12-month climatological time series is in a single netCDF file with variable dimensions (12, latitude, longitude).  In v1.1 the PMP relies on the time index in the climatologies so the details of the time axis are not important.   For the monthly mean time series however (used for the ENSO statistics), the details of the time model are critical.  In v1.1 However,  there is a powerful UV-CDAT utility that is included in the PMP that can be used to “span in time” across multiple files.   [CDSCAN](http://uvcdat.llnl.gov/documentation/cdms/cdms_7.html)is a command line operation that can be used to create an xml that can be read by the PMP (via CDMS).   An [example ](https://github.com/PCMDI/pcmdi_metrics/blob/master/demo/GFDL/createXmlAndNcs.py)is provided with GFDL data.



