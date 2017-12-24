Stage: Initial Development

Timespan: 12/24/2017-

Tasks:
* Provide command-line interface using the argparse module.  
Name/status/date: Created 12/24/2017  
**NOTE**: System sanity checks should be performed by a function call after argument parsing.  If the sanity option was specified then exit the program with exit code 0.
Currently available options should be:  
-h, --help (automatically added by the argparse module)  
-s, --sanity, "Perform system sanity checks to ensure the run-time environment is properly configured."  
