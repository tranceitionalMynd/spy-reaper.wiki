* _Cache the SPY historical data in a database_  
Stage: after initial development
  
* _Investigate if there is a way to partition the account balance for use by several clientIDs_.  This would allow for use of several independent algorithms on one account.  This would be especially useful for testing the performance of multiple algorithms or settings with a single paper account.
Stage: useful after initial development
  
* _See if there is a way to identify or store the transactions made by an algorithm_  This would assist with algorithm performance tracking.  
  
* _Consider profitable methods of hedging_ to make gains when the stop loss would normally result in a loss  
  
* _Add an API for returning calculations on data and account information_.  Requests for data will be received on a socket or other mechanism for IPC.  Consider implementing a RESTful API or simply providing JSON format information over the socket. Consider necessary security measures.  


