# Binance Futures Testnet Trading Bot

## Features
- Place MARKET and LIMIT orders
- Supports BUY and SELL
- CLI-based input
- Logging of API requests/responses
- Error handling and validation

## Setup

1. Clone repo
2. Install dependencies:
   pip install -r requirements.txt

3. Add API keys in `.env`

## Usage

### Market Order
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

### Limit Order
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 60000

## Logs
Check `trading_bot.log`

## Assumptions
- Using Binance Futures Testnet
- Only USDT-M pairs supported