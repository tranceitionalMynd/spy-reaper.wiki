Stage: Initial Development

Timespan: 12/24/2017-

Tasks:
* **1.** _Provide command-line interface using the argparse module._  
Reference: https://docs.python.org/3/library/argparse.html  
Name/status/date: Jamiel/assigned/12-26-2017  
System sanity checks should be performed by a function call after argument parsing.  If the sanity option was specified then exit the program with exit code 0.  Import local ../lib files after sanity checks.
Currently available options should be:  
-h, --help (automatically added by the argparse module)  
-s, --sanity, "Perform system sanity checks to ensure the run-time environment is properly configured."  
-p, --port, "Port to connect to the TWS server on."  
-i, --ip, "IP or hostname of the TWS server."
  
* **2.** _Add unit test directory and first unit test using the unittest module._  The first unit test should assert that the system sanity check function does not raise an ExceptionError.  
Reference: https://docs.python.org/3/library/unittest.html  
Name/status/date: Created/Tyler/12-24-2017  
  
* **3.** ~~_Add TWS API version check to system sanity checks_~~.  The TWS API version can be queried with ibapi.get_version_string().  The TWS API version string should be 9.73.2.  
Name/status/date: Michael/Completed/12-27-2017  
  
* **4.** ~~_Add TWS server version check to system sanity checks._~~  The TWS server version can be queried with: EClient.serverVersion.  
Name/status/date: Michael/completed/1/1/2018  

* **5.** _Add class Data definition in new file lib/data.py._ Class initialization accepts a ticker symbol as a parameter, which it stores as self.ticker.  Add a method, Data.historical(), which returns 150 day historical data using Google Finance API.    
Reference: https://chrisconlan.com/download-historical-stock-data-google-r-python/
https://www.alphavantage.co/    
Name/status/date: Assigned/Michael/12-30-2017  
**NEXT**: store 150-day historical data locally in a database

* **6.** _Calculate slowk and slowd stochastics using historical data for SPY in a new file lib/formulas.py_  
Reference: https://stackoverflow.com/questions/30261541/slow-stochastic-implementation-in-python-pandas  
Name/status/date: Created 12/25/2017  
  
* **7.** _Add class Stock definition in new file lib/stock.py._  Class initialization accepts a ticker symbol as a parameter, which it stores as self.ticker.  On initialization, the Stock class will store its 150-day historical data in self.historical_data.  Add a method Stock.slow_stochastics(), which returns slowk,slowd.  
Name/status/date: Created 12/25/2017  

* **8.** _Add a unit test which uses sample historical data with known slowk,slowd values._  Assert that Stock.slow_stochastics calculates slowk,slowd correctly.  
Name/status/date: Created 12/25/2017  
  
* **9.** _Add a class Account definition in new file lib/account.py._  Class initialization accepts a ClientApp instance as a parameter, which it stores as self.client_app.  Add a method Account.stock_transactions(), which returns a list of stock transactions in chronological order.  Add a member, Stock.transactions, which stores the result of account.stock_transactions() in Stock.__init__().  Add client_app as a parameter to Stock.__init__() and store in Stock.client_app.  
Name/status/date: Created 12/25/2017  

* **10.** _Add a method, Stock.trading_shares(), which calculates the number of bought shares since the last sell._  The method returns the minimum of the number of bought shares and the number of currently owned shares.  
Name/status/date: Created 12/25/2017  

* **11.** _Add a method, Stock.trading_price(), which calculates and returns the average price of the shares counted by Stock.trading_shares()._  
Name/status/date: Created 12/25/2017  
  
* **12.** _Add a method, Stock.days_since_last_loss(), which returns the number of days which has passed since the last transaction which had negative returns._  
Name/status/date: Created 12/25/2017  
  
* **13.** _Add a method, Stock.last_close(), which returns the last closing price of the stock._  
Name/status/date: Created 12/25/2017  
  
* **14.** _Add a method, Account.margin_funds(), which returns the amount of margin funds available for trading._  
Name/status/date: Created 12/25/2017
  
* **15.** _Add a method, Account.cash_balance(), which returns the amount of tradeable cash in the account._  Tradeable cash excludes margin funds.  If the margin funds are greater than the amount of cash in the account, then account.cash_balance() includes unsettled funds, otherwise it excludes them.  
Name/status/date: Created 12/25/2017  
  
* **16.** _Add a method, Account.buying_power(margin_requirement, stop_loss, portfolio_percentage), which returns the maximum buying power for a single ticker_ based off of the following rules:  
margin_requirement is an optional parameter. If not provided, portfolio_percentage must be < (remaining cash in portfolio / portfolio value)  
The margin requirement must not be violated at the stop loss  
The margin requirement is automatically adjusted based off of concentrated portfolio rules  
Reference: https://ibkr.info/node/1124, https://www.investopedia.com/articles/investing/060314/guide-buying-etfs-margin.asp
Name/status/date: Created 12/25/2017  
  
* **17.** _Add a method, Account.calculate_commissions(ticker, investment_type, shares), which predicts the cost of commissions_ for trading the specified number of shares of the specified type of investment.  Look up the current price per share if the commission can change based off of share price, and adjust the commission calculation accordingly.  
Name/status/date: Created 12/25/2017  
  
* **18.** _Add a function, target_shares(Stock, percentage) which calculates the number of shares to buy_ based off of:
Estimated commissions  
Desired portfolio percentage provided by the stock  
Margin requirements  
Rounding down to the nearest whole share  
Name/status/date: Created 12/25/2017  
  
* **19.** _Add continuous integration to the repo_.  Run unit tests and a trailing whitespace check on pull requests.  Tyler can host a Jenkins server if necessary.  
Name/status/date: Created/Tyler/12-29-2017. 
  