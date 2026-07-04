# Trading_Bot_Submission
Sample trading bot using python Binance library for a single market and limit order
\# Binance Futures Testnet Trading Bot



\## Overview



This project implements a simplified Python trading bot for the Binance USDT-M Futures Testnet.



The application is developed as a \*\*single Google Colab notebook (`.ipynb`)\*\* and demonstrates placing:



\* One \*\*MARKET BUY\*\* order

\* One \*\*LIMIT SELL\*\* order



The notebook uses the \*\*Binance Futures Testnet API\*\* and includes input validation, API interaction, structured logging, and exception handling.



\---



\## Features



\* Places one MARKET BUY order

\* Places one LIMIT SELL order

\* Uses Binance USDT-M Futures Testnet

\* Logs API requests, responses, and errors

\* Handles API and network exceptions

\* Generates a log file for order execution

\* Uses environment variables to securely manage API credentials



\---



\## Requirements



\* Python 3.x

\* Google Colab

\* Binance Futures Testnet account

\* Binance Futures Testnet API Key

\* Binance Futures Testnet Secret Key



\---



\## Python Dependencies



Install the required libraries in Google Colab:



```python

!pip install python-binance python-dotenv

```



\---



\## API Configuration



Create a `.env` file containing your Binance Testnet API credentials. A sample .env file is provided.Replace <> with the keys:



```text

BINANCE\_API\_KEY=YOUR\_TESTNET\_API\_KEY

BINANCE\_API\_SECRET=YOUR\_TESTNET\_SECRET\_KEY

```



Upload the `.env` file to the Google Colab session before running the notebook.



The notebook automatically loads the credentials using the `python-dotenv` library.



\---



\## Running the Notebook



1\. Open the notebook in Google Colab.

2\. Upload the `.env` file containing your API credentials.

3\. Install the required dependencies.

4\. Execute all notebook cells sequentially.



The notebook automatically:



\* Connects to the Binance Futures Testnet

\* Places one MARKET BUY order

\* Places one LIMIT SELL order

\* Displays the order request and response

\* Writes execution details to the log file



No command-line arguments are required since the order parameters are predefined in the notebook.



\---



\## Order Details



\### MARKET Order



\* Symbol: BTCUSDT

\* Side: BUY

\* Type: MARKET

\* Quantity: 0.001



\### LIMIT Order



\* Symbol: BTCUSDT

\* Side: SELL

\* Type: LIMIT

\* Quantity: 0.001

\* Price: 100000 USDT



The LIMIT order price is intentionally set away from the current market price so that the order remains pending on the Testnet.



\---



\## Logging



Execution logs are generated automatically during runtime.



The log file contains:



\* Order request parameters

\* Binance API responses

\* Success messages

\* Error messages

\* Exception tracebacks (if any)



\---



\## Assumptions



\* A valid Binance Futures Testnet account is available.

\* Testnet API credentials are stored in the uploaded `.env` file.

\* Internet connectivity is available.

\* The notebook is executed in Google Colab.

\* The predefined LIMIT order price remains outside the current market price.



\---



\## Author



\*\*Bhavani Kondapalli\*\*



