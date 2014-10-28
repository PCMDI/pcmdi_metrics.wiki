Step 1: Ensure your target machine has the following packages installed
* gfortran/gcc (http://gcc.gnu.org/wiki/GFortranBinaries)
* git (http://git-scm.com/downloads)

Step 2: Get the latest version of the install script

    wget --no-check-certificate https://raw.githubusercontent.com/PCMDI/pcmdi_metrics/master/install_metrics.bash

Step 3: Edit the script to reflect your preferences, mainly you will need to edit

    ## Directory where to install UVCDAT and the METRICS Packages
    install_prefix="PCMDI_METRICS" ; # relative path where UV-CDAT will be installed
    ## Temporary build directory
    build_directory=""${install_prefix}/tmp" ; # relative path where temporary build files will be stored
    ## Speed up your build by increasing the following to match your number of processors
    num_cpus=4 ; # number of cpus/cores available to the build (more = faster)
    ## Do we want to build with graphics capabilities
    build_graphics=false
    ## Do we want to build with CMOR
    build_cmor=false
    ## Do we build UV-CDAT with parallel capabilities (MPI)
    build_parallel=false

   On some systems you might need to specify the path of your local certificate (usually leave it blank), e.g.:

    certificate=${HOME}/ca.llnl.gov.pem.cer

Step 4: run the install script

    bash install_metrics.bash
    
    Upon successful installation, the following confirmation will be presented:
    
    *******************************
    UVCDAT - master - Install Success
    Metrics - master - Install Success
    *******************************
    Please test as follows:
    source ${cdat_home}/bin/setup_runtime.sh
    pcmdi_metrics_driver.py -p ${install_prefix}/test/pcmdi/basic_test_parameters_file.py
    compare:
    > diff ${install_prefix}/test/pcmdi/tos_2.5x2.5_esmf_linear_metrics.json.good
    pcmdi_install_test_results/metrics_results/installationTest/tos_2.5x2.5_esmf_linear_metrics.json"
    *******************************
    Create your customized input_parameters.py (inspire yourself from examples in ${install_prefix}/doc/pcmdi_input_parameters_sample.py
    Once you have a parameter file run:
    source ${install_prefix}/bin/setup_runtime.sh
    pcmdi_metrics_driver.py -p /path/to/your/edited/parameter_file.py
    *******************************
    Once everything is ok, you can safely remove the temporary directory: ${build_directory}
    *******************************

Step 5: Create a parameter file for your run, you can inspire yourself from examples located in the metrics/doc subdirectory

Step 6: Run the metrics package

     > pcmdi_metrics_driver.py -p /path/to/your/edited/parameter_file.py

