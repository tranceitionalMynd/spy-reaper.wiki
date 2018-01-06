* 1. _Create a local MongoDB database with hypothetical and (reasonably) arbitrary stock transactions._  "Columns" should contain: stock ticker (string), transaction type ("buy" or "sell" for now), number of shares (integer), date of transaction (date), price per share (float). Databases and IPC (interprocess communication) with the Python application will provide data for the front end.  
Sell dates should be after a buy of the same ticker. Price per share should be positive. Shares should be positive and whole numbers.
Name/date/status: 2018-1-4/**assigned to Tyler**. Tyler who will provide a script for a sample database creation.  
    
* 2. ~~_Create a backend Express.js application (in ui/app.js) that runs on the default port and serves a page with text "Home" (no need for HTML for now)._~~ A sidebar, HTML/CSS formatting, and summary of the purpose of the UI will be added to the home page later.  Submit changes to UI/app.js in a pull request when complete. Contact Tyler via Skype for questions about Express.js if necessary.   
Name/date/status: 2018-1-4/completed by Aswath.  
  
Topics to learn about: Node.js MongoDB library, grunt, gulp, ejs, express.js