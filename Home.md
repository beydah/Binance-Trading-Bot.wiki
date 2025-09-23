# Binance Trading Bot - Wiki

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Core Components](#core-components)
   - [Bot Engine](#bot-engine)
   - [Trading Module](#trading-module)
   - [Data Management](#data-management)
   - [Indicators](#indicators)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Usage](#usage)
7. [Trading Strategies](#trading-strategies)
8. [Backtesting](#backtesting)
9. [Security](#security)
10. [Troubleshooting](#troubleshooting)
11. [FAQ](#faq)

## Overview

The Binance Trading Bot is a sophisticated trading automation system that integrates with the Binance cryptocurrency exchange. It provides automated trading capabilities, technical analysis, and portfolio management through a Telegram interface.

## Architecture

The bot follows a modular architecture with clear separation of concerns:

```
src/
├── main.py                # Entry point
├── engine/
│   ├── bot/              # Telegram bot and message handling
│   ├── data/             # Data management and I/O operations
│   ├── settings/         # Configuration and API settings
│   └── trade/            # Trading logic and indicators
```

## Core Components

### Bot Engine
- Manages the Telegram bot interface
- Handles user commands and notifications
- Processes trading signals and executes trades

### Trading Module
- Implements trading strategies
- Manages buy/sell orders
- Handles position sizing and risk management
- Supports DCA (Dollar-Cost Averaging) strategies

### Data Management
- Fetches and processes market data
- Manages local data storage
- Handles wallet and transaction history

### Indicators
- Technical indicators including:
  - RSI (Relative Strength Index)
  - StochRSI (Stochastic RSI)
  - EMA (Exponential Moving Average)
  - MA (Moving Average)
  - Custom DCA signals

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/binance-trading-bot.git
   cd binance-trading-bot
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

1. Create a `.env` file in the root directory with your API keys:
   ```
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token
   TELEGRAM_USER_ID=your_telegram_user_id
   BINANCE_API_KEY=your_binance_api_key
   BINANCE_API_SECRET=your_binance_api_secret
   ```

2. Configure trading parameters in the settings files as needed.

## Usage

1. Start the bot:
   ```bash
   python src/main.py
   ```

2. Interact with the bot through Telegram using the configured commands.

## Trading Strategies

The bot implements several trading strategies, including:

### DCA (Dollar-Cost Averaging)
- Automatically buys assets at regular intervals
- Reduces impact of market volatility
- Configurable intervals and amounts

### Technical Analysis Based
- Uses RSI, StochRSI, and moving averages
- Generates buy/sell signals based on technical indicators
- Customizable indicator parameters

## Backtesting

The bot includes backtesting capabilities to evaluate trading strategies:
- Test strategies against historical data
- Performance metrics and analytics
- Risk/reward analysis

## Security

- **Important**: Never share your API keys or `.env` file
- Use read-only API keys if possible
- Regularly monitor your account activity
- The bot only requires trading permissions, not withdrawal permissions

## Troubleshooting

### Common Issues
1. **API Connection Issues**
   - Verify your API keys
   - Check your internet connection
   - Ensure Binance API is operational

2. **Dependency Issues**
   - Ensure all dependencies are installed
   - Use the exact versions specified in requirements.txt

3. **Permission Issues**
   - Check file permissions for data storage
   - Ensure the bot has write access to its working directory

## FAQ

### Is this bot suitable for beginners?
This bot is designed for users with some trading experience. It's recommended to test with small amounts first.

### What's the minimum investment required?
The minimum investment depends on the trading pairs and your risk tolerance. Check Binance's minimum trade amounts for specific pairs.

### How often does the bot trade?
Trading frequency depends on market conditions and your strategy settings. The bot can be configured for both high-frequency and long-term trading.

### Is my money safe?
While the bot implements safety measures, all trading involves risk. Never invest more than you can afford to lose.

### How can I contribute?
See our [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to the project.
