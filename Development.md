Stage: Initial Development

Timespan: 12/24/2017-

Tasks:
* Provide command-line interface using the argparse module.  
Reference: https://docs.python.org/3/library/argparse.html  
Name/status/date: Created 12/24/2017  
System sanity checks should be performed by a function call after argument parsing.  If the sanity option was specified then exit the program with exit code 0.
Currently available options should be:  
-h, --help (automatically added by the argparse module)  
-s, --sanity, "Perform system sanity checks to ensure the run-time environment is properly configured."  
  
* Add unit test directory and first unit test using the unittest module.  The first unit test should assert that the system sanity check function does not raise an ExceptionError.  
Reference: https://docs.python.org/3/library/unittest.html  
Name/status/date: Created 12/24/2017  
  
* Add TWS API version check to system sanity checks.  Investigate how to query the API version and implement.  The TWS API version should be 973.05.  
Name/status/date: Created 12/24/2017  
  
