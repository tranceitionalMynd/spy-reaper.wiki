Stage: Initial Development

Timespan: 12/24/2017-

Tasks:
* Provide command-line interface using the argparse module.  
Reference: https://docs.python.org/3/library/argparse.html  
Name/status/date: Created 12/24/2017  
System sanity checks should be performed by a function call after argument parsing.  If the sanity option was specified then exit the program with exit code 0.  Import local ../lib files after sanity checks.
Currently available options should be:  
-h, --help (automatically added by the argparse module)  
-s, --sanity, "Perform system sanity checks to ensure the run-time environment is properly configured."  
-p, --port, "Port to connect to the TWS server on."  
  
* Add unit test directory and first unit test using the unittest module.  The first unit test should assert that the system sanity check function does not raise an ExceptionError.  
Reference: https://docs.python.org/3/library/unittest.html  
Name/status/date: Created 12/24/2017  
  
* Add TWS API version check to system sanity checks.  The TWS API version can be queried with ibapi.get_version_string().  The TWS API version string should be 9.73.2.  
Name/status/date: Created 12/24/2017  
  
* Add TWS server version check to system sanity checks.  The TWS server version can be queried with: EClient.serverVersion.  
Name/status/date: Created 12/25/2017  

* Add class Data definition in new file lib/data.py. Class initialization accepts a ticker symbol as a parameter, which it stores as self.ticker.  Add a method, Data.historical(), which returns 150 day historical data using Google Finance API.    
Reference: https://chrisconlan.com/download-historical-stock-data-google-r-python/  
Name/status/date: Created 12/25/2017  
**NEXT**: store 150-day historical data locally in a database

* Calculate slowk and slowd stochastics using historical data for SPY in a new file lib/calculations.py  
Reference: https://stackoverflow.com/questions/30261541/slow-stochastic-implementation-in-python-pandas  
Name/status/date: Created 12/25/2017  
  
* Add class Stock definition in new file lib/stock.py.  Class initialization accepts a ticker symbol as a parameter, which it stores as self.ticker.  On initialization, the Stock class will store its 150-day historical data in self.historical_data.  Add a method Stock.slow_stochastics(), which returns slowk,slowd.  
Name/status/date: Created 12/25/2017  

* Add a unit test which uses sample historical data with known slowk,slowd values.  Assert that Stock.slow_stochastics calculates slowk,slowd correctly.  
Name/status/date: Created 12/25/2017  
  
* Add a class Account definition in new file lib/account.py.  Class initialization accepts a ClientApp instance as a parameter, which it stores as self.client_app.  Add a method Account.stock_history(), which returns a list of stock transactions in chronological order.  Add a member, Stock.transactions, which stores the result of account.stock_history() in Stock.__init__(), add client_app as a parameter to Stock.__init__().  
Name/status/date: Created 12/25/2017  

* Add a method, stock.summary