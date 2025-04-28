import asyncio
from ccxt.async_support import binance, kucoin

# === CONFIG ===
API_KEYS = {
    'binance': {'apiKey': 'YOUR_BINANCE_KEY', 'secret': 'YOUR_BINANCE_SECRET'},
    'kucoin':  {'apiKey': 'YOUR_KUCOIN_KEY',  'secret': 'YOUR_KUCOIN_SECRET', 'password': 'YOUR_KUCOIN_PW'},
}
SYMBOL = 'BTC/USDT'
MIN_SPREAD = 0.2   # minimum price gap in USD
TRADE_AMOUNT = 0.001  # BTC per arbitrage
POLL_INTERVAL = 3  # seconds

# === GLOBAL STATE ===
orderbooks = {'binance': None, 'kucoin': None}

# === UTILITIES ===
async def fetch_balance(exchange, asset):
    try:
        resp = await exchange.fetch_balance()
        return resp['free'].get(asset, 0)
    except Exception as e:
        print(f"Balance fetch error on {exchange.id}: {e}")
        return 0

# === DATA FETCHING ===
async def fetch_orderbook(exchange, exchange_name):
    try:
        ob = await exchange.fetch_order_book(SYMBOL)
        orderbooks[exchange_name] = ob
    except Exception as e:
        print(f"Orderbook fetch error on {exchange_name}: {e}")
        orderbooks[exchange_name] = None

# === ARBITRAGE LOGIC ===
async def arbitrage_check(binance_ex, kucoin_ex):
    B = orderbooks['binance']
    K = orderbooks['kucoin']
    if not B or not K or not B['bids'] or not B['asks'] or not K['bids'] or not K['asks']:
        return

    b_bid = B['bids'][0][0]
    b_ask = B['asks'][0][0]
    k_bid = K['bids'][0][0]
    k_ask = K['asks'][0][0]

    # Binance buy, KuCoin sell
    if k_bid - b_ask > MIN_SPREAD:
        print(f"Arbitrage Opportunity: Buy on Binance at {b_ask}, Sell on KuCoin at {k_bid}")
        await execute_trade(binance_ex, 'buy', b_ask)
        await execute_trade(kucoin_ex,  'sell', k_bid)

    # KuCoin buy, Binance sell
    if b_bid - k_ask > MIN_SPREAD:
        print(f"Arbitrage Opportunity: Buy on KuCoin at {k_ask}, Sell on Binance at {b_bid}")
        await execute_trade(kucoin_ex,  'buy', k_ask)
        await execute_trade(binance_ex, 'sell', b_bid)

# === TRADE EXECUTION ===
async def execute_trade(exchange, side, price):
    symbol = SYMBOL
    amount = TRADE_AMOUNT
    try:
        if side == 'buy':
            order = await exchange.create_limit_buy_order(symbol, amount, price)
        else:
            order = await exchange.create_limit_sell_order(symbol, amount, price)
        print(f"{exchange.id.upper()} {side.upper()} {amount}@{price} -- Order ID: {order['id']}")
    except Exception as e:
        print(f"Trade error on {exchange.id}: {side} {amount}@{price} -- {e}")

# === MAIN LOOP ===
async def main():
    # Instantiate exchanges ONCE
    binance_ex = binance(API_KEYS['binance'])
    kucoin_ex = kucoin(API_KEYS['kucoin'])

    try:
        while True:
            await asyncio.gather(
                fetch_orderbook(binance_ex, 'binance'),
                fetch_orderbook(kucoin_ex, 'kucoin')
            )
            await arbitrage_check(binance_ex, kucoin_ex)
            await asyncio.sleep(POLL_INTERVAL)
    finally:
        await binance_ex.close()
        await kucoin_ex.close()

if __name__ == '__main__':
    asyncio.run(main())

    
