Step 1: Get the latest version of the install script

    wget --no-check-certificate http://github.com/UV-CDAT/wgne-wgcm_metrics/blob/master/install_metrics.bash

Step 2: Edit the script to reflect your preferences, mainly you will need to edit

    install_prefix="WGNE"
    num_cpus=16

   On some system you might need to specify the path of your local certificate (usually leave it blank), e.g.:

    certificate=${HOME}/ca.llnl.gov.pem.cer

Step 3: run the install script

    bash install_script.bash

Step 4: Create a parameter file for your run, you can inspire yourself from the example ones in the doc directory (see install_script output for exact path)

Step 5: Run the metrics package

     ${install_prefix}/bin/python ${install_prefix}/bin/wgne_metrics_driver.py -p /path/to/your/edited/parameter_file.py

