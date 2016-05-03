GETTING STARTED
----------------

Installation requirements and instructions are available at: https://github.com/PCMDI/pcmdi_metrics/wiki/Install

Some installation support for modeling groups participating in CMIP is available via pcmdi-metrics@llnl.gov

Once the package has been successfully installed, the user needs to configure his/her environment to run the package with one of the following two commands, depending on their shell environment (BASH/TCSH/CSH):

```> source {install_prefix}/bin/setup_runtime.sh``` **BASH**

or

```> source {install_prefix}/bin/setup_runtime.csh``` **TCSH/CSH**

**NOTE:  The environment must be set for every window where the metrics package is executed.**

Once the environment is set up, some basic tests of the package can be run to verify everything is properly configured.  

```> pcmdi_metrics_driver.py -p {install_prefix}/test/basic_test_parameters_file.py```

This will have produced some test results in tos_2.5x2.5_esmf_linear_metrics.json which can be compared with expected results: 

```> diff {install_prefix}/test/pcmdi/installationTest/tos_2.5x2.5_esmf_linear_metrics.json.good pcmdi_install_test_results/metrics_results/installationTest/tos_2.5x2.5_esmf_linear_metrics.json```

Once everything is ok, you can safely remove the temporary directory

```> rm -rf {install_prefix}/tmp```


USING THE PCMDI METRICS PACKAGE
-----------------------------------
A number of demo scripts are available in the subdirectory {install_prefix}/demo - these files have been generated for testing use on systems at GFDL (analysis) and NCAR (yellowstone).

The following steps outline basic usage of the package:

1) The user needs to prepare their model data so that it can be read by the metrics package.  A way this can be guaranteed is by following the CMIP/CF conventions. It is not necessary to use CMOR, but CF conventions need to followed.  The user can map their variable names to to those used in CMIP (see parameter file below), i.e., their data does not have to use the PCMDI variable names.  At present, PCMDIs metrics package expects climatological annual cycle data (12 months).

2) The user prepares an input parameter file (see below).  

3) The package is executed from the terminal prompt with something like:

```> pcmdi_metrics_driver.py -p MY_parameter_file.py```   

4) Results are output in JSON files which are easy to read and use. The results are organized as nested python dictionaries which are easy to access and manipulate.  Examples are available in the file {install_prefix}/doc/simple_json_test.py    
