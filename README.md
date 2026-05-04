# Polymarket Copy Trading Bot

An automated copy trading bot for Polymarket that monitors top traders and automatically replicates their trades on the Polygon network.

**🔗 Repository**: [https://github.com/vladmeer/polymarket-copytrading-bot-py](https://github.com/vladmeer/polymarket-copytrading-bot-py)

## 📋 Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Trading Strategies](#trading-strategies)
- [Available Commands](#available-commands)
- [Configuration Reference](#configuration-reference)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [License](#license)

## ✨ Features

- **Automated Copy Trading**: Automatically copies trades from selected traders
- **Multiple Trading Strategies**: PERCENTAGE, FIXED, and ADAPTIVE strategies
- **Risk Management**: Configurable order size limits, position limits, and daily volume limits
- **Real-time Monitoring**: WebSocket-based trade monitoring
- **Trader Research Tools**: Find and analyze top-performing traders
- **Simulation & Backtesting**: Test strategies before going live
- **Position Management**: Tools to manage and close positions
- **Comprehensive Logging**: Detailed logs for monitoring and debugging

## 📦 Prerequisites

Before setting up the bot, ensure you have:

1. **Python 3.10 or higher**
   ```bash
   python --version  # Should be 3.10+
   ```

2. **A Polygon wallet** with:
   - USDC tokens for trading
   - MATIC (POL) for gas fees (~$5-10 recommended)

3. **MongoDB database** (free tier available at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register))

4. **Polygon RPC endpoint** (free options available):
   - [Infura](https://infura.io) (recommended)
   - [Alchemy](https://www.alchemy.com)
   - [Ankr](https://www.ankr.com)

5. **Trader addresses** to copy from:
   - Find top traders on [Polymarket Leaderboard](https://polymarket.com/leaderboard)
   - Or use [Predictfolio](https://predictfolio.com)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/vladmeer/polymarket-copytrading-bot-py.git
cd polymarket-copytrading-bot-py
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Or if using a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run Setup Wizard

The interactive setup wizard will guide you through configuration:

```bash
python -m src.scripts.setup.setup
```

This will create a `.env` file with all necessary configuration.

## ⚙️ Configuration

### Quick Setup (Recommended)

Use the interactive setup wizard:

```bash
python -m src.scripts.setup.setup
```

The wizard will prompt you for:
1. **Traders to copy** - Ethereum addresses of traders to follow
2. **Your wallet** - Polygon wallet address and private key
3. **Database** - MongoDB connection string
4. **RPC endpoint** - Polygon RPC URL
5. **Trading strategy** - Copy strategy and risk limits

### Manual Configuration

If you prefer to configure manually, create a `.env` file in the project root:

```env
# Traders to Copy (comma-separated or JSON array)
USER_ADDRESSES='0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb0,0x7c3db723f1d4d8cb9c550095203b686cb11e5c6b'

# Your Wallet
PROXY_WALLET='0xYourWalletAddress'
PRIVATE_KEY='your_private_key_without_0x_prefix'

# Database
MONGO_URI='mongodb+srv://username:password@cluster.mongodb.net/database'

# Blockchain RPC
RPC_URL='https://polygon-mainnet.infura.io/v3/YOUR_PROJECT_ID'

# Polymarket Endpoints (usually don't need to change)
CLOB_HTTP_URL='https://clob.polymarket.com/'
CLOB_WS_URL='wss://ws-subscriptions-clob.polymarket.com/ws'
USDC_CONTRACT_ADDRESS='0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174'

# Trading Strategy
COPY_STRATEGY='PERCENTAGE'  # PERCENTAGE, FIXED, or ADAPTIVE
COPY_SIZE='10.0'            # Percentage or fixed amount
TRADE_MULTIPLIER='1.0'      # Multiplier (1.0 = normal, 2.0 = 2x, etc.)

# Risk Limits
MAX_ORDER_SIZE_USD='100.0'
MIN_ORDER_SIZE_USD='1.0'
MAX_POSITION_SIZE_USD=''     # Optional: max total position size
MAX_DAILY_VOLUME_USD=''      # Optional: max daily volume

# Bot Behavior
FETCH_INTERVAL='1'           # Seconds between trade checks
RETRY_LIMIT='3'              # Max retries for failed operations
TOO_OLD_TIMESTAMP='24'       # Hours before considering trade too old

# Network Settings
REQUEST_TIMEOUT_MS='10000'
NETWORK_RETRY_LIMIT='3'
```

See [Configuration Reference](#configuration-reference) for all available options.

## 🎯 Quick Start

1. **Run the setup wizard**:
   ```bash
   python -m src.scripts.setup.setup
   ```

2. **Verify system status**:
   ```bash
   python -m src.scripts.setup.system_status
   ```

3. **Fund your wallet**:
   - Add USDC to your Polygon wallet
   - Add MATIC (POL) for gas fees

4. **Start the bot**:
   ```bash
   python -m src.main
   ```

5. **Monitor performance**:
   ```bash
   python -m src.scripts.wallet.check_my_stats
   python -m src.scripts.wallet.check_recent_activity
   ```

## 💻 Usage

### Starting the Bot

```bash
python -m src.main
```

The bot will:
- Connect to MongoDB
- Initialize CLOB client
- Start monitoring selected traders
- Automatically execute copy trades

Press `Ctrl+C` to gracefully shutdown.

### Viewing Help

```bash
python -m src.scripts.setup.help
```

## 📊 Trading Strategies

### PERCENTAGE Strategy (Default)

Copies a fixed percentage of the trader's order size.

**Example**: If trader buys $100 and `COPY_SIZE=10.0`, bot buys $10.

```env
COPY_STRATEGY='PERCENTAGE'
COPY_SIZE='10.0'  # 10% of trader's order
```

### FIXED Strategy

Copies a fixed dollar amount per trade, regardless of trader's order size.

**Example**: If `COPY_SIZE=50.0`, bot always buys $50.

```env
COPY_STRATEGY='FIXED'
COPY_SIZE='50.0'  # Always $50 per trade
```

### ADAPTIVE Strategy

Dynamically adjusts percentage based on trader's order size:
- Small orders: Higher percentage
- Large orders: Lower percentage

```env
COPY_STRATEGY='ADAPTIVE'
COPY_SIZE='10.0'
ADAPTIVE_MIN_PERCENT='5.0'   # For large orders
ADAPTIVE_MAX_PERCENT='15.0'  # For small orders
ADAPTIVE_THRESHOLD_USD='500.0'  # Threshold in USD
```

### Trade Multipliers

Apply multipliers to increase or decrease trade sizes:

**Single Multiplier**:
```env
TRADE_MULTIPLIER='2.0'  # 2x all trades
```

**Tiered Multipliers** (advanced):
```env
TIERED_MULTIPLIERS='1-10:2.0,10-100:1.0,100-500:0.5,500+:0.2'
```
- Trades $1-10: 2x multiplier
- Trades $10-100: 1x multiplier
- Trades $100-500: 0.5x multiplier
- Trades $500+: 0.2x multiplier

## 📝 Available Commands

### Setup & Configuration

```bash
python -m src.scripts.setup.setup              # Interactive setup wizard
python -m src.scripts.setup.system_status       # Verify system status
python -m src.scripts.setup.help                # Show help message
```

### Wallet Management

```bash
python -m src.scripts.wallet.check_proxy_wallet        # Check wallet balance
python -m src.scripts.wallet.view_trading_statistics  # View trading statistics
python -m src.scripts.wallet.check_recent_activity    # Recent trading activity
python -m src.scripts.wallet.verify_allowance          # Verify USDC allowance
python -m src.scripts.wallet.check_allowance          # Check and set allowance
python -m src.scripts.wallet.compare_wallets          # Compare two wallets
python -m src.scripts.wallet.locate_eoa_wallet         # Locate EOA wallet
```

### Position Management

```bash
python -m src.scripts.position.sell_position_manually  # Manually sell position
python -m src.scripts.position.close_stale_positions   # Close old positions
python -m src.scripts.position.close_resolved_positions # Close resolved positions
python -m src.scripts.position.redeem_resolved_positions # Redeem resolved positions
```

### Trader Research

```bash
python -m src.scripts.research.discover_top_traders    # Find top traders
python -m src.scripts.research.discover_low_risk_traders # Find low-risk traders
python -m src.scripts.research.scan_top_traders        # Scan top traders
python -m src.scripts.research.discover_traders_from_markets # Discover traders from markets
```

### Simulation & Backtesting

```bash
python -m src.scripts.simulation.simulate_profitability  # Simulate trader profitability
python -m src.scripts.simulation.simulate_profitability_legacy # Legacy simulation logic
python -m src.scripts.simulation.run_simulations        # Run batch simulations
python -m src.scripts.simulation.compare_results        # Compare results
python -m src.scripts.simulation.audit_copy_trading     # Audit algorithm
```

## 🔧 Configuration Reference

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `USER_ADDRESSES` | Comma-separated trader addresses | `'0x742d...,0x7c3d...'` |
| `PROXY_WALLET` | Your Polygon wallet address | `'0xYourWallet...'` |
| `PRIVATE_KEY` | Private key (without 0x) | `'abc123...'` |
| `MONGO_URI` | MongoDB connection string | `'mongodb+srv://...'` |
| `RPC_URL` | Polygon RPC endpoint | `'https://polygon-mainnet...'` |
| `CLOB_HTTP_URL` | Polymarket HTTP API | `'https://clob.polymarket.com/'` |
| `CLOB_WS_URL` | Polymarket WebSocket | `'wss://ws-subscriptions...'` |
| `USDC_CONTRACT_ADDRESS` | USDC contract on Polygon | `'0x2791Bca1f2de4661...'` |

### Trading Strategy Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `COPY_STRATEGY` | Strategy type: PERCENTAGE, FIXED, ADAPTIVE | `'PERCENTAGE'` |
| `COPY_SIZE` | Copy size (% or $) | `'10.0'` |
| `TRADE_MULTIPLIER` | Trade multiplier | `'1.0'` |
| `TIERED_MULTIPLIERS` | Tiered multipliers (advanced) | - |

### Risk Management Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MAX_ORDER_SIZE_USD` | Maximum order size | `'100.0'` |
| `MIN_ORDER_SIZE_USD` | Minimum order size | `'1.0'` |
| `MAX_POSITION_SIZE_USD` | Max total position size | - |
| `MAX_DAILY_VOLUME_USD` | Max daily volume | - |

### Bot Behavior Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `FETCH_INTERVAL` | Seconds between checks | `'1'` |
| `RETRY_LIMIT` | Max retries | `'3'` |
| `TOO_OLD_TIMESTAMP` | Hours before trade is too old | `'24'` |
| `REQUEST_TIMEOUT_MS` | Request timeout (ms) | `'10000'` |
| `NETWORK_RETRY_LIMIT` | Network retry limit | `'3'` |

### Adaptive Strategy Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ADAPTIVE_MIN_PERCENT` | Min % for large orders | Same as `COPY_SIZE` |
| `ADAPTIVE_MAX_PERCENT` | Max % for small orders | Same as `COPY_SIZE` |
| `ADAPTIVE_THRESHOLD_USD` | Threshold in USD | `'500.0'` |

## 🔍 Troubleshooting

### Common Issues

**1. Missing Environment Variables**
```
Error: Missing required environment variables
```
**Solution**: Run `python -m src.scripts.setup.setup` to configure.

**2. Invalid Wallet Address**
```
Error: Invalid PROXY_WALLET address format
```
**Solution**: Ensure address starts with `0x` and is 42 characters long.

**3. MongoDB Connection Failed**
```
Error: Invalid MONGO_URI
```
**Solution**: 
- Verify MongoDB connection string
- Check IP whitelist in MongoDB Atlas
- Ensure database user has proper permissions

**4. RPC Connection Failed**
```
Error: Invalid RPC_URL
```
**Solution**:
- Verify RPC endpoint is correct
- Check if RPC provider has rate limits
- Try a different RPC provider

**5. Insufficient Balance**
```
Error: Insufficient balance
```
**Solution**:
- Add USDC to your wallet
- Ensure you have MATIC for gas fees
- Check `MAX_ORDER_SIZE_USD` is not too high

**6. Allowance Issues**
```
Error: Insufficient allowance
```
**Solution**: Run `python -m src.scripts.wallet.check_allowance` to set allowance.

### Getting Help

1. **Check system status**:
   ```bash
   python -m src.scripts.setup.system_status
   ```

2. **View logs**:
   - Logs are stored in `logs/` directory
   - Check latest log file for errors

3. **Verify configuration**:
   - Review `.env` file
   - Ensure all required variables are set

## 🔒 Security

### Important Security Tips

1. **Use a Dedicated Wallet**
   - Never use your main wallet
   - Only keep trading capital in the bot wallet
   - Never share your private key

2. **Protect Your Private Key**
   - Never commit `.env` file to git
   - Use environment variables in production
   - Consider using a hardware wallet for large amounts

3. **Start Small**
   - Test with small amounts first
   - Monitor the bot regularly
   - Gradually increase position sizes

4. **Monitor Regularly**
   - Check bot status frequently
   - Review trading activity
   - Set up alerts if possible

5. **Risk Management**
   - Set appropriate `MAX_ORDER_SIZE_USD`
   - Use `MAX_POSITION_SIZE_USD` to limit exposure
   - Consider `MAX_DAILY_VOLUME_USD` for daily limits

### .env File Security

Add `.env` to `.gitignore` to prevent committing secrets:

```gitignore
.env
.env.backup
*.log
__pycache__/
data/
```

**Note**: All output files (logs, simulations, strategies, cache) are consolidated under the `data/` directory:
- `data/logs/` - Bot log files
- `data/simulations/` - Simulation results
- `data/strategies/` - Strategy analysis results
- `data/cache/` - Cached trader data

## 📚 Additional Resources

- **GitHub Repository**: https://github.com/vladmeer/polymarket-copytrading-bot-py
- **Polymarket**: https://polymarket.com
- **Polymarket Leaderboard**: https://polymarket.com/leaderboard
- **Predictfolio**: https://predictfolio.com
- **MongoDB Atlas**: https://www.mongodb.com/cloud/atlas
- **Infura**: https://infura.io
- **Alchemy**: https://www.alchemy.com

## 📄 License

See [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This bot is provided as-is for educational and research purposes. Trading cryptocurrencies and prediction markets involves substantial risk of loss. Always:

- Start with small amounts
- Monitor the bot regularly
- Understand the risks involved
- Never trade more than you can afford to lose
- Do your own research before copying traders

The authors and contributors are not responsible for any losses incurred while using this bot.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request on [GitHub](https://github.com/vladmeer/polymarket-copytrading-bot-py).

## 📧 Support

For issues and questions:
1. Check the [Troubleshooting](#troubleshooting) section
2. Review logs in `data/logs/` directory
3. Run `python -m src.scripts.setup.system_status` for diagnostics
4. Open an issue on [GitHub](https://github.com/vladmeer/polymarket-copytrading-bot-py/issues)

---

**Happy Trading! 🚀**

