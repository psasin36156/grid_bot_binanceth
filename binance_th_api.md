# 📘 Binance Thailand API Documentation

## 📌 General Information
- **Base Endpoint**: `https://api.binance.th`  
- All endpoints return **JSON** (object or array).  
- Data is returned in ascending order (oldest first, newest last).  
- All time-related fields use **milliseconds**.  

---

## ⏳ Rate Limits

### General Info
- Interval letters for headers:  
  - `S` → SECOND  
  - `M` → MINUTE  
  - `H` → HOUR  
  - `D` → DAY  
- Example: `intervalNum=5` with `intervalLetter=M` → *Every 5 minutes*.  
- **HTTP 429** is returned if limits are exceeded.  

### IP Limits
- Every response includes:  
  ```
  X-MBX-USED-WEIGHT-(intervalNum)(intervalLetter)
  ```
- Each route has a **weight** (heavier endpoints consume more quota).  
- Violating rate limits repeatedly → **IP ban** (`418`).  
- `Retry-After` header specifies cooldown time.  
- Limits are **IP-based**, not API key–based.  
- ✅ Recommended: use **WebSocket** for market data to avoid limits.  

### Order Rate Limits
- Successful order responses include:  
  ```
  X-MBX-ORDER-COUNT-(intervalNum)(intervalLetter)
  ```
- Rejected orders may not return this header.  
- Limits apply **per account**.  

---

## 🔐 Endpoint Security Types

| Security Type   | Description |
|-----------------|-------------|
| **NONE**        | No API key required |
| **USER_STREAM** | Requires a valid API key |
| **SIGNED**      | Requires API key **and** signature |

- **API Keys**:  
  - Passed via header → `X-MBX-APIKEY`  
  - Case sensitive  
  - Can be restricted by type (e.g., SIGNED only).  
  - Default: access to all secure routes.  

---

## 🔏 SIGNED Endpoints

### Requirements
- **Signature** parameter (HMAC SHA256).  
- Signature uses:
  ```
  HMAC_SHA256(secretKey, totalParams)
  ```
- `totalParams = query string + request body`.  
- Not case sensitive.  

### Timing Security
- Requires `timestamp` param (in ms).  
- Optional `recvWindow` (default = 5000 ms, max = 60000 ms).  
- Validation logic:
  ```javascript
  if (timestamp < (serverTime + 1000) && (serverTime - timestamp) <= recvWindow) {
      // process request
  } else {
      // reject request
  }
  ```

⚠️ **Best practice**: keep `recvWindow <= 5000`  

---

## 📌 SIGNED Endpoint Example: `POST /api/v1/order`

### Example 1: Request Body

**Request Body**
```txt
symbol=LTCBTC
&side=BUY
&type=LIMIT
&timeInForce=GTC
&quantity=1
&price=0.1
&recvWindow=5000
&timestamp=1499827319559
```

**Signature**
```bash
echo -n "symbol=LTCBTC&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=0.1&recvWindow=5000&timestamp=1499827319559" | openssl dgst -sha256 -hmac "SECRET_KEY"
```

**Curl Command**
```bash
curl -H "X-MBX-APIKEY: <API_KEY>"   -X POST 'https://api.binance.th/api/v1/order'   -d 'symbol=LTCBTC&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=0.1&recvWindow=5000&timestamp=1499827319559&signature=<SIGNATURE>'
```

---

### Example 2: Query String

**Query String**
```txt
symbol=LTCBTC
&side=BUY
&type=LIMIT
&timeInForce=GTC
&quantity=1
&price=0.1
&recvWindow=5000
&timestamp=1499827319559
```

**Signature**
```bash
echo -n "symbol=LTCBTC&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=0.1&recvWindow=5000&timestamp=1499827319559" | openssl dgst -sha256 -hmac "SECRET_KEY"
```

**Curl Command**
```bash
curl -H "X-MBX-APIKEY: <API_KEY>"   -X POST 'https://api.binance.th/api/v1/order?symbol=LTCBTC&side=BUY&type=LIMIT&timeInForce=GTC&quantity=1&price=0.1&recvWindow=5000&timestamp=1499827319559&signature=<SIGNATURE>'
```

---

### Example 3: Mixed (Query + Body)

**Query String**
```txt
symbol=LTCBTC
&side=BUY
&type=LIMIT
&timeInForce=GTC
```

**Request Body**
```txt
quantity=1
&price=0.1
&recvWindow=5000
&timestamp=1499827319559
```

**Curl Command**
```bash
curl -H "X-MBX-APIKEY: <API_KEY>"   -X POST 'https://api.binance.th/api/v1/order?symbol=LTCBTC&side=BUY&type=LIMIT&timeInForce=GTC'   -d 'quantity=1&price=0.1&recvWindow=5000&timestamp=1499827319559&signature=<SIGNATURE>'
```

ℹ️ Note: Signature changes if you mix query + body (no `&` between last query param and first body param).  

---

## 📡 WebSocket Streams

### General Info
- Two base endpoints:  
  - **GLOBAL symbols** → `wss://www.binance.th/stream`  
  - **SITE symbols** → `wss://stream-th.2meta.app/stream`  

- To find symbol type:  
  - `GET /api/v1/symbolType`  
  - `GET /api/v1/exchangeInfo`  

- Combined streams →  
  ```
  ?streams=<streamName1>/<streamName2>/<streamName3>
  ```
  Example:  
  ```
  wss://www.binance.th/stream?streams=btcusdt@aggTrade/btcusdt@depth
  ```

- Combined stream payload format:  
  ```json
  {
    "stream": "<streamName>",
    "data": { ... rawPayload ... }
  }
  ```

- All symbols → lowercase.  

---

### Subscribe to a Stream

**Request**
```json
{
  "method": "SUBSCRIBE",
  "params": [
    "btcusdt@aggTrade",
    "btcusdt@depth"
  ],
  "id": 1
}
```

**Response**
```json
{
  "result": null,
  "id": 1
}
```

---

## 📖 Public API Definitions

### Ping
- **Endpoint**: `GET /api/v1/ping`  
- **Description**: Test connectivity to the server.  
- **Response**:
  ```json
  {}
  ```

### Server Time
- **Endpoint**: `GET /api/v1/time`  
- **Description**: Get current server time.  
- **Response**:

  ```json
  {
    "serverTime": 1499827319559
  }
  ```

*(Add more endpoints here as needed)*  

---

## ✅ Usage Notes
- Always check response headers for **rate limits**.  
- Use **WebSocket** where possible for market data.  
- Handle `429` and `418` correctly (respect `Retry-After`).  
- SIGNED endpoints require correct `timestamp` and `signature`.  

---

## 📖 Public API Definitions 

### Terminology
- **base asset** → the asset that is the quantity of a symbol.  
- **quote asset** → the asset that is the price of a symbol.  

---

### ENUM Definitions

#### Order Status (`status`)
| Status            | Description |
|-------------------|-------------|
| **NEW**           | The order has been accepted by the engine. |
| **PARTIALLY_FILLED** | A part of the order has been filled. |
| **FILLED**        | The order has been completed. |
| **CANCELED**      | The order has been canceled by the user. |
| **REJECTED**      | The order was not accepted by the engine and not processed. |
| **EXPIRED**       | The order was canceled according to the order type's rules (e.g. LIMIT FOK orders with no fill, LIMIT IOC or MARKET orders that partially fill) or by the exchange, (e.g. orders canceled during liquidation, orders canceled during maintenance). |

---

#### Order Types (`orderTypes`, `type`)
- LIMIT  
- MARKET  
- STOP_LOSS (*)  
- STOP_LOSS_LIMIT  
- TAKE_PROFIT (*)  
- TAKE_PROFIT_LIMIT  
- LIMIT_MAKER (*)  

---

#### Order Response Type (`newOrderRespType`)
- ACK  
- RESULT  
- FULL  

---

#### Order Side (`side`)
- BUY  
- SELL  

---

#### Time in Force (`timeInForce`)
| Status | Description |
|--------|-------------|
| **GTC** | Good Til Canceled. An order will be on the book unless the order is canceled. |
| **IOC** | Immediate Or Cancel. An order will try to fill the order as much as it can before the order expires. |
| **FOK** | Fill or Kill. An order will expire if the full order cannot be filled upon execution. |

---

#### Kline / Candlestick Chart Intervals
- `m` → minutes  
- `h` → hours  
- `d` → days  
- `w` → weeks  
- `M` → months  

Available intervals:  
`1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 3d, 1w, 1M`  

---

#### Rate Limiters (`rateLimitType`)
- REQUEST_WEIGHT  
- ORDERS  
- RAW_REQUESTS  

---

#### Rate Limit Intervals (`interval`)
- SECOND  
- MINUTE  
- DAY  

---
## ⚙️ Filters

Filters define trading rules on a symbol or an exchange. Filters come in two forms: **symbol filters** and **exchange filters**.

---

### 🔹 Symbol Filters

#### PRICE_FILTER
The `PRICE_FILTER` defines the price rules for a symbol. There are 3 parts:
- **minPrice** defines the minimum price/stopPrice allowed; disabled when `minPrice == 0`.
- **maxPrice** defines the maximum price/stopPrice allowed; disabled when `maxPrice == 0`.
- **tickSize** defines the intervals that a price/stopPrice can be increased/decreased by; disabled when `tickSize == 0`.

Any of the above variables can be set to `0`, which disables that rule in the price filter.  
To pass the price filter, the following must be true for `price/stopPrice` of the enabled rules:
- `price >= minPrice`
- `price <= maxPrice`
- `(price - minPrice) % tickSize == 0`

**/exchangeInfo format:**
  ```json
  {
"filterType": "PRICE_FILTER",
"minPrice": "0.00000100",
"maxPrice": "100000.00000000",
"tickSize": "0.00000100"
}
  ```

---

#### PERCENT_PRICE
The `PERCENT_PRICE` filter defines a valid range for a price based on the average of previous trades.  
`avgPriceMins` is the number of minutes the average price is calculated over. `0` means the last price is used.

To pass the percent price filter, the following must be true for `price`:
- `price <= weightedAveragePrice * multiplierUp`
- `price >= weightedAveragePrice * multiplierDown`

**/exchangeInfo format:**
  ```json
  {
"filterType": "PERCENT_PRICE",
"multiplierUp": "1.3000",
"multiplierDown": "0.7000",
"avgPriceMins": 5
}
  ```

---

#### LOT_SIZE
The `LOT_SIZE` filter defines the quantity (aka "lots") rules for a symbol. There are 3 parts:
- **minQty** defines the minimum `quantity/icebergQty` allowed.
- **maxQty** defines the maximum `quantity/icebergQty` allowed.
- **stepSize** defines the intervals that a `quantity/icebergQty` can be increased/decreased by.

To pass the lot size filter, the following must be true for `quantity/icebergQty`:
- `quantity >= minQty`
- `quantity <= maxQty`
- `(quantity - minQty) % stepSize == 0`

**/exchangeInfo format:**
  ```json
{
"filterType": "LOT_SIZE",
"minQty": "0.00100000",
"maxQty": "100000.00000000",
"stepSize": "0.00100000"
}
  ```

---

#### MIN_NOTIONAL
The `MIN_NOTIONAL` filter defines the minimum notional value allowed for an order on a symbol.  
An order's notional value is `price * quantity`.  
`applyToMarket` determines whether the `MIN_NOTIONAL` filter is also applied to MARKET orders. Since MARKET orders have no explicit price, an average price is used over the last `avgPriceMins` minutes. `avgPriceMins = 0` means the last price is used.

**/exchangeInfo format:**
  ```json
  {
"filterType": "MIN_NOTIONAL",
"minNotional": "0.00100000",
"applyToMarket": true,
"avgPriceMins": 5
}
  ```
---

#### ICEBERG_PARTS
The `ICEBERG_PARTS` filter defines the maximum parts an iceberg order can have.  
The number of `ICEBERG_PARTS` is defined as `CEIL(qty / icebergQty)`.

**/exchangeInfo format:**
  ```json
{
"filterType": "ICEBERG_PARTS",
"limit": 10
}
  ```
---

#### MARKET_LOT_SIZE
The `MARKET_LOT_SIZE` filter defines quantity rules specifically for **MARKET** orders on a symbol. There are 3 parts:
- **minQty** defines the minimum quantity allowed.
- **maxQty** defines the maximum quantity allowed.
- **stepSize** defines the intervals that quantity can be increased/decreased by.

To pass the market lot size filter, the following must be true for `quantity`:
- `quantity >= minQty`
- `quantity <= maxQty`
- `(quantity - minQty) % stepSize == 0`

**/exchangeInfo format:**
  ```json
{
"filterType": "MARKET_LOT_SIZE",
"minQty": "0.00100000",
"maxQty": "100000.00000000",
"stepSize": "0.00100000"
}
  ```
---

#### MAX_NUM_ORDERS
The `MAX_NUM_ORDERS` filter defines the maximum number of orders an account is allowed to have **open on a symbol**.  
Both "algo" orders and normal orders are counted.

**/exchangeInfo format:**
  ```json
{
"filterType": "MAX_NUM_ORDERS",
"limit": 25
}
  ```

---

### 🔹 Exchange Filters

#### EXCHANGE_MAX_NUM_ORDERS
Defines the maximum number of orders an account is allowed to have open on the **exchange**.  
Both "algo" orders and normal orders are counted.

#### EXCHANGE_MAX_NUM_ALGO_ORDERS (*)
Defines the maximum number of **algo** orders an account is allowed to have open on the **exchange**.  
"Algo" orders are `STOP_LOSS`, `STOP_LOSS_LIMIT`, `TAKE_PROFIT`, and `TAKE_PROFIT_LIMIT` orders.

---

### ⚠️ Tips
The entries marked with "(*)" may **NOT** be supported by **SITE** symbols.