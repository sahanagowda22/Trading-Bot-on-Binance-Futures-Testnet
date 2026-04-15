# Binance Futures Testnet Trading Bot

Overview
This project is a Python-based CLI trading bot that interacts with Binance Futures Testnet (USDT-M). It allows users to place MARKET and LIMIT orders with proper validation, logging, and error handling.

Features
- Place MARKET and LIMIT orders
- Supports BUY and SELL sides
- CLI-based input using argparse
- Input validation
- Logging of API requests, responses, and errors
- Modular code structure

Project Structure
trading_bot/
│
├── bot/
│   ├── client.py        # Binance client wrapper
│   ├── orders.py        # Order execution logic
│   ├── validators.py    # Input validation
│   ├── logging_config.py
│
├── cli.py               # CLI entry point
├── requirements.txt
├── README.md

Setup Instructions

1. Clone the repository:
   git clone <your_repo_link>

2. Navigate to the project:
   cd trading_bot

3. Create virtual environment:
   python -m venv venv
   venv\Scripts\activate

4. Install dependencies:
   pip install -r requirements.txt

5. Add API keys in `.env` file:
   API_KEY=your_testnet_api_key
   API_SECRET=your_testnet_secret

Usage

#Market Order
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

#Limit Order
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 75000

#Logs
All logs are stored in:
trading_bot.log

#Assumptions
- Uses Binance Futures Testnet
- Only USDT-M trading pairs supported

#Future Improvements
- Add Stop-Limit orders
- Add automated trading strategies
- Add UI interface
