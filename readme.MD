# MCP STOCK QUERY SYSTEM
A simple mcp client and mcp server. <br>
The stock retrieval system uses a .csv file for the data and yahoo finance for analysing ticker. <br>
LLM -> Gemini 

#### Dependencies
- mcp[cli]==1.8.1 - Model Context Protocol framework
- yfinance==0.2.61 - Yahoo Finance API wrapper
- google-genai==1.15.0 - Google Gemini AI client
- python-dotenv==1.1.0 - Environment variable management

### Output
Stock prices can be fetched and 2 stock prices can be compared

What is your query? → what is the current stock price of microsoft?   
--------------------------------------------------
The User Input is :  what is the current stock price of microsoft?
Connection established, creating session...
[agent] Session created, initializing...
[agent] MCP session initialized
To execute the User Query: what is the current stock price of microsoft? - The Identified tool is get_stock_price, and the parameters required are {'symbol': 'MSFT'}
The current price of MSFT is $522.48 (from Yahoo Finance)
--------------------------------------------------



What is your query? → compare apple, adobe  stock prices              
--------------------------------------------------
The User Input is :  compare apple, adobe  stock prices 
Connection established, creating session...
[agent] Session created, initializing...
[agent] MCP session initialized
To execute the User Query: compare apple, adobe  stock prices  - The Identified tool is compare_stocks, and the parameters required are {'symbol1': 'AAPL', 'symbol2': 'ADBE'}
AAPL ($232.78 (YF)) is lower than ADBE ($348.58 (YF)).
--------------------------------------------------
