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


USER GUIDE PMP v1.1
-------------------
