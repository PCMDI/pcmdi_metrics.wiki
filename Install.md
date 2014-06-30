Step 1: Ensure your target machine has the following packages installed
* gfortran/gcc (http://gcc.gnu.org/wiki/GFortranBinaries)
* git (http://git-scm.com/downloads)

Step 2: Get the latest version of the install script

    wget --no-check-certificate https://raw.githubusercontent.com/PCMDI/wgne-wgcm_metrics/master/install_metrics.bash

Step 3: Edit the script to reflect your preferences, mainly you will need to edit

    install_prefix="WGNE" ; # relative path where UV-CDAT will be installed
    build_directory="WGNE/tmp" ; # relative path where temporary build files will be stored
    num_cpus=16 ; # number of cpus/cores available to the build (more = faster)

   On some systems you might need to specify the path of your local certificate (usually leave it blank), e.g.:

    certificate=${HOME}/ca.llnl.gov.pem.cer

Step 4: run the install script

    bash install_script.bash
    
    Upon successful installation, the following confirmation will be presented:
    
    *******************************
    UVCDAT - master - Install Success
    Create your customized input_parameters.py - inspire yourself from examples in:
    ${install_prefix}/metrics/doc/wgne_input_parameters_sample.py
    Once you have a parameter file run:
    ${install_prefix}/bin/python /export/durack1/131113_WGNE/wgne-wgcm_metrics
    ${install_prefix}/bin/wgne_metrics_driver.py -p /path/to/your/edited/parameter_file.py
    *******************************

Step 5: Create a parameter file for your run, you can inspire yourself from examples located in the metrics/doc subdirectory

Step 6: Run the metrics package

     ${install_prefix}/bin/python ${install_prefix}/bin/wgne_metrics_driver.py -p /path/to/your/edited/parameter_file.py

