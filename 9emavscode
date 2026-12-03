# main.py
# Nifty Intraday Option Buying Algo — Dhan Cloud Code Runner
# Strategy: 9 EMA crossover on 5-min Nifty candles → buy ITM CE/PE
# Live orders are opt-in; the default is paper mode.

import binascii
import json
import os
import time
import base64
import requests
import pandas as pd
from datetime import datetime, timezone, timedelta

# ─── Credentials ────────────────────────────────────────────────────────────



ACCESS_TOKEN = "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJ1c2VyUmVnaW9uIjoiUjEiLCJpc3MiOiJkaGFuIiwicGFydG5lcklkIjoiIiwiZXhwIjoxNzk2MzcxOTQyLCJpYXQiOjE3OTYyODU1NDIsInRva2VuQ29uc3VtZXJUeXBlIjoiU0VMRiIsIndlYmhvb2tVcmwiOiIiLCJkaGFuQ2xpZW50SWQiOiIxMTA5MDc3MzQwIn0.fdLlAMIahKVPFZx2Up1Ugb6eW8MQsqxxRNkoWjKymRnBJU58HAvQGIZzfnNezJczOxhJgGDtuWj9xxsvhJnCIg"
CLIENT_ID = "1109077340"


BASE_URL = "https://api.dhan.co/v2"
HEADERS  = {"access-token": ACCESS_TOKEN, "Content-Type": "application/json"}

# ─── Dashboard Inputs ────────────────────────────────────────────────────────
_raw = "{{DHAN_INPUTS}}"
DASHBOARD_INPUTS = {}
if _raw and not _raw.startswith("{{"):
    try:
        DASHBOARD_INPUTS = json.loads(base64.b64decode(_raw).decode())
    except (ValueError, binascii.Error) as e:
        print(f"Invalid DHAN_INPUTS; using safe defaults: {e}")

def _as_bool(value) -> bool:
    if isinstance(value, bool):
        return value
    return str(value).strip().lower() in {"1", "true", "yes", "on"}

# ─── Config ──────────────────────────────────────────────────────────────────
LIVE              = _as_bool(DASHBOARD_INPUTS.get("live", False))
LOTS              = int(DASHBOARD_INPUTS.get("lots", 1))
EMA_PERIOD        = 9
CANDLE_INTERVAL   = "5"
NIFTY_SECURITY_ID = "13"
NIFTY_SEGMENT     = "IDX_I"

SL_PCT            = 0.20
TARGET_PCT        = 0.40
TRAIL_TRIGGER_PCT = 0.20
TRAIL_PCT         = 0.10

MAX_TRADES        = 3
MAX_DAILY_LOSS    = 3000        # Rs

ENTRY_START       = (9, 20)
ENTRY_END         = (14, 45)
SQUAREOFF_TIME    = (15, 15)

POLL_INTERVAL        = 2        # active-position monitoring
CANDLE_POLL_INTERVAL = 10       # retry candle/data lookup without missing delayed updates

IST = timezone(timedelta(hours=5, minutes=30))

# ─── Helpers ─────────────────────────────────────────────────────────────────
def emit(data: dict):
    print(f"@@DHAN_OUTPUT {json.dumps(data)}")

def log(msg: str):
    print(f"[{datetime.now(IST).strftime('%H:%M:%S')}] {msg}")

DATA_SUB_MSG = (
    "Market data unavailable: your Dhan account is not subscribed to the Data APIs. "
    "Enable it at web.dhan.co -> Profile / My Account -> DhanHQ Trading APIs "
    "(https://dhanhq.co) -> subscribe to the Data API plan, then regenerate your "
    "access token and re-run."
)

def _check_data_access(resp: requests.Response) -> bool:
    if resp.status_code == 401:
        log("Dhan API authentication failed (HTTP 401); verify the client ID and access token.")
        return False
    if resp.status_code == 403:
        log("Dhan API access forbidden (HTTP 403); verify account permissions and data subscription.")
        return False
    body = {}
    try:
        body = resp.json()
    except ValueError:
        body = {}
    if not isinstance(body, dict):
        body = {}
    err = str(body.get("errorCode", "")) + str(body.get("message", "")).lower()
    if "905" in err or "not subscribed" in err or "data api" in err or "not available" in err:
        log(DATA_SUB_MSG)
        return False
    return True

# ─── Market Data ─────────────────────────────────────────────────────────────
def fetch_intraday_candles() -> pd.DataFrame | None:
    today = datetime.now(IST).strftime("%Y-%m-%d")
    payload = {
        "securityId":      NIFTY_SECURITY_ID,
        "exchangeSegment": NIFTY_SEGMENT,
        "instrument":      "INDEX",
        "interval":        CANDLE_INTERVAL,
        "fromDate":        today,
        "toDate":          today,
    }
    try:
        r = requests.post(f"{BASE_URL}/charts/intraday", headers=HEADERS,
                          json=payload, timeout=10)
        if not _check_data_access(r):
            return None
        if r.status_code != 200:
            log(f"Candle fetch HTTP {r.status_code}: {r.text[:200]}")
            return None
        d = r.json()
        # Dhan intraday endpoint returns data dict directly (no status wrapper)
        if isinstance(d, dict) and "close" in d:
            data = d
        elif isinstance(d, dict) and d.get("status") == "success" and d.get("data"):
            data = d["data"]
        else:
            log(f"Candle fetch unexpected response: {str(d)[:200]}")
            return None
        # Validate all required keys present
        for key in ("open", "high", "low", "close", "volume", "timestamp"):
            if key not in data or not data[key]:
                log(f"Candle data missing key '{key}'")
                return None
        df = pd.DataFrame({
            "timestamp": pd.to_datetime(data["timestamp"], unit="s", utc=True)
                           .tz_convert(IST),
            "open":   data["open"],
            "high":   data["high"],
            "low":    data["low"],
            "close":  data["close"],
            "volume": data["volume"],
        })
        df = df.sort_values("timestamp").reset_index(drop=True)
        log(f"Candles fetched: {len(df)} bars | last close: {df['close'].iloc[-1]:.2f}")
        return df
    except Exception as e:
        log(f"fetch_intraday_candles exception: {e}")
        return None

def fetch_ltp(security_id: str, segment: str) -> float | None:
    """
    Fetch LTP for a single instrument.
    Handles both index (IDX_I) and equity/FNO (NSE_EQ, NSE_FNO) segments.
    Dhan LTP response: {"status":"success","data":{"NSE_FNO":{"1234":{"last_price":...}}}}
    """
    payload = {segment: [int(security_id)]}
    try:
        r = requests.post(f"{BASE_URL}/marketfeed/ltp", headers=HEADERS,
                          json=payload, timeout=5)
        if not _check_data_access(r):
            return None
        if r.status_code != 200:
            log(f"LTP HTTP {r.status_code} for {segment}:{security_id}: {r.text[:150]}")
            return None
        d = r.json()
        log(f"LTP raw response [{segment}:{security_id}]: {str(d)[:200]}")
        if d.get("status") != "success":
            log(f"LTP non-success: {d}")
            return None
        seg_data = d.get("data", {}).get(segment, {})
        # Key may be string or int — try both
        entry = seg_data.get(str(security_id)) or seg_data.get(int(security_id))
        if entry is None:
            log(f"LTP entry not found in response for {segment}:{security_id} | keys: {list(seg_data.keys())}")
            return None
        # last_price key
        ltp = entry.get("last_price") or entry.get("lastPrice") or entry.get("ltp")
        if ltp is None:
            log(f"LTP price key not found in entry: {entry}")
            return None
        return float(ltp)
    except Exception as e:
        log(f"fetch_ltp exception [{segment}:{security_id}]: {e}")
        return None

# ─── Security Master ─────────────────────────────────────────────────────────
_security_cache: pd.DataFrame | None = None

def get_security_list() -> pd.DataFrame | None:
    global _security_cache
    if _security_cache is not None:
        return _security_cache
    url = "https://images.dhan.co/api-data/api-scrip-master.csv"
    try:
        df = pd.read_csv(url, low_memory=False)
        # Normalize column names
        df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
        log(f"Security master loaded: {len(df)} rows | columns: {list(df.columns[:10])}")
        _security_cache = df
        return df
    except Exception as e:
        log(f"Security list fetch failed: {e}")
        return None

def _col(df: pd.DataFrame, *candidates: str) -> str | None:
    """Return the first column name from candidates that exists in df."""
    for c in candidates:
        if c in df.columns:
            return c
    return None

def _nifty_symbol_mask(symbols: pd.Series) -> pd.Series:
    normalized = symbols.astype("string").str.upper().str.strip()
    return normalized.eq("NIFTY") | normalized.str.startswith("NIFTY-", na=False)

def get_nearest_weekly_expiry(df: pd.DataFrame, option_type: str) -> str | None:
    today = datetime.now(IST).date()
    try:
        # Detect actual column names defensively
        col_symbol   = _col(df, "sem_trading_symbol", "sm_symbol_name", "symbol_name", "symbol", "trading_symbol")
        col_inst     = _col(df, "sem_instrument_name", "sm_instrument_name", "instrument_name", "instrument")
        col_opt_type = _col(df, "sem_option_type", "sm_option_type", "option_type")
        col_expiry   = _col(df, "sem_expiry_date", "sm_expiry_date", "expiry_date", "expiry")

        if not all([col_symbol, col_inst, col_opt_type, col_expiry]):
            log(f"Expiry lookup: missing columns. Available: {list(df.columns[:20])}")
            return None

        opts = df[
            _nifty_symbol_mask(df[col_symbol]) &
            (df[col_inst].str.upper().str.strip().isin(["OPTIDX", "OPT"])) &
            (df[col_opt_type].str.upper().str.strip() == option_type.upper())
        ].copy()

        if opts.empty:
            log(f"No NIFTY options found. Sample {col_symbol}: {df[col_symbol].unique()[:5]}")
            return None

        opts["expiry_dt"] = pd.to_datetime(opts[col_expiry], dayfirst=False,
                                            errors="coerce").dt.date
        future = opts[opts["expiry_dt"] >= today]["expiry_dt"].dropna().unique()
        if len(future) == 0:
            return None
        nearest = str(sorted(future)[0])
        log(f"Nearest {option_type} expiry: {nearest}")
        return nearest
    except Exception as e:
        log(f"get_nearest_weekly_expiry error: {e}")
        return None

def find_option_security(df: pd.DataFrame, strike: float, option_type: str,
                          expiry: str) -> tuple[str | None, int]:
    try:
        col_symbol   = _col(df, "sem_trading_symbol", "sm_symbol_name", "symbol_name", "symbol", "trading_symbol")
        col_inst     = _col(df, "sem_instrument_name", "sm_instrument_name", "instrument_name", "instrument")
        col_opt_type = _col(df, "sem_option_type", "sm_option_type", "option_type")
        col_expiry   = _col(df, "sem_expiry_date", "sm_expiry_date", "expiry_date", "expiry")
        col_strike   = _col(df, "sem_strike_price", "sm_strike_price", "strike_price", "strike")
        col_sec_id   = _col(df, "sem_smst_security_id", "sem_security_id", "sm_security_id", "security_id", "securityid")
        col_lot      = _col(df, "sem_lot_units", "sm_lot_size", "lot_size", "lotsize")

        if not all([col_symbol, col_inst, col_opt_type, col_expiry, col_strike, col_sec_id, col_lot]):
            log(f"find_option_security: missing columns. Available: {list(df.columns[:20])}")
            return None, 0

        mask = (
            _nifty_symbol_mask(df[col_symbol]) &
            (df[col_inst].str.upper().str.strip().isin(["OPTIDX", "OPT"])) &
            (df[col_opt_type].str.upper().str.strip() == option_type.upper()) &
            (df[col_strike].astype(float) == float(strike)) &
            (pd.to_datetime(df[col_expiry], dayfirst=False, errors="coerce")
               .dt.strftime("%Y-%m-%d") == expiry)
        )
        rows = df[mask]
        if rows.empty:
            log(f"No security found: NIFTY {strike} {option_type} {expiry}")
            return None, 0

        row    = rows.iloc[0]
        sec_id = str(int(row[col_sec_id]))
        lot_value = pd.to_numeric(row[col_lot], errors="coerce")
        if pd.isna(lot_value) or lot_value <= 0:
            log(f"Invalid lot size for NIFTY {strike} {option_type} {expiry}: {row[col_lot]}")
            return None, 0
        lot = int(lot_value)
        log(f"Option found: securityId={sec_id} lot={lot} | {option_type} {strike} {expiry}")
        return sec_id, lot
    except Exception as e:
        log(f"find_option_security error: {e}")
        return None, 0

def get_itm_strike(spot: float, option_type: str, depth: int = 1) -> float:
    """Return ITM strike 'depth' strikes in-the-money from spot (50-pt grid)."""
    base = round(spot / 50) * 50
    if option_type.upper() == "CE":
        return base - depth * 50
    else:
        return base + depth * 50

# ─── EMA Signal ──────────────────────────────────────────────────────────────
def compute_ema_signal(df: pd.DataFrame) -> str | None:
    """
    Returns 'CE', 'PE', or None.
    Signal: price crosses above 9-EMA → CE; crosses below → PE.
    Uses second-to-last confirmed candle for crossover detection.
    """
    if df is None or len(df) < EMA_PERIOD + 1:
        return None
    closes = df["close"].values
    ema = pd.Series(closes).ewm(span=EMA_PERIOD, adjust=False).mean().values
    # Use confirmed closed candles: [-3] → [-2] crossover; [-1] is live/incomplete
    prev_close, prev_ema = closes[-3], ema[-3]
    curr_close, curr_ema = closes[-2], ema[-2]
    log(f"EMA check | prev close={prev_close:.2f} ema={prev_ema:.2f} | "
        f"curr close={curr_close:.2f} ema={curr_ema:.2f}")
    if prev_close <= prev_ema and curr_close > curr_ema:
        return "CE"
    if prev_close >= prev_ema and curr_close < curr_ema:
        return "PE"
    return None

# ─── Order Placement ─────────────────────────────────────────────────────────
def place_order(security_id: str, transaction_type: str, quantity: int,
                order_type: str = "MARKET", price: float = 0,
                trigger_price: float = 0) -> str | None:
    body = {
        "dhanClientId":      CLIENT_ID,
        "transactionType":   transaction_type,
        "exchangeSegment":   "NSE_FNO",
        "productType":       "INTRADAY",
        "orderType":         order_type,
        "securityId":        security_id,
        "quantity":          quantity,
        "price":             round(price, 2),
        "triggerPrice":      round(trigger_price, 2),
        "validity":          "DAY",
        "disclosedQuantity": 0,
    }
    try:
        r = requests.post(f"{BASE_URL}/orders", headers=HEADERS,
                          json=body, timeout=10)
        if r.status_code != 200:
            log(f"Order HTTP {r.status_code}: {r.text[:300]}")
            return None
        d = r.json()
        if (
            isinstance(d, dict)
            and d.get("status") == "success"
            and isinstance(d.get("data"), dict)
        ):
            oid = d["data"].get("orderId")
            if oid:
                log(f"Order placed: {oid} | {transaction_type} {quantity}")
                return str(oid)
        log(f"Order failed: {d}")
        return None
    except Exception as e:
        log(f"place_order exception: {e}")
        return None

def get_order_fill_price(order_id: str) -> float | None:
    last_status = "UNKNOWN"
    for _ in range(20):
        try:
            r = requests.get(f"{BASE_URL}/orders/{order_id}",
                             headers=HEADERS, timeout=5)
            if r.status_code == 200:
                d = r.json()
                if (
                    isinstance(d, dict)
                    and d.get("status") == "success"
                    and isinstance(d.get("data"), dict)
                ):
                    o = d["data"]
                    last_status = str(o.get("orderStatus", "UNKNOWN")).upper()
                    if last_status == "TRADED":
                        fill_price = float(o.get("averageTradedPrice", 0))
                        if fill_price > 0:
                            return fill_price
                    elif last_status in {"REJECTED", "CANCELLED", "EXPIRED"}:
                        log(f"Order {order_id} ended with status {last_status}: {o}")
                        return None
            else:
                last_status = f"HTTP_{r.status_code}"
        except (requests.RequestException, ValueError, TypeError, KeyError, AttributeError) as e:
            last_status = f"ERROR: {e}"
        time.sleep(0.5)
    log(f"Order {order_id} was not confirmed fully filled; last status: {last_status}")
    return None

def report_unconfirmed_order(action: str, order_id: str | None) -> None:
    order_ref = order_id or "unknown order ID"
    message = (
        f"{action} order {order_ref} is not confirmed fully filled. "
        "Check the Dhan order book and positions before restarting the strategy."
    )
    log(f"CRITICAL: {message}")
    emit({"status": "failed", "message": message})

# ─── Trade State ─────────────────────────────────────────────────────────────
class Trade:
    def __init__(self, option_type, strike, security_id, lot_size,
                 entry_price, quantity, entry_time):
        self.option_type  = option_type
        self.strike       = strike
        self.security_id  = security_id
        self.lot_size     = lot_size
        self.entry_price  = entry_price
        self.quantity     = quantity
        self.entry_time   = entry_time
        self.sl           = round(entry_price * (1 - SL_PCT), 2)
        self.target       = round(entry_price * (1 + TARGET_PCT), 2)
        self.peak_price   = entry_price
        self.trailing_sl  = None
        self.exit_price   = None
        self.exit_time    = None
        self.exit_reason  = None
        self.pnl          = 0.0

    def update_trailing(self, ltp: float):
        profit_pct = (ltp - self.entry_price) / self.entry_price
        if profit_pct >= TRAIL_TRIGGER_PCT:
            new_trail = round(ltp * (1 - TRAIL_PCT), 2)
            if self.trailing_sl is None or new_trail > self.trailing_sl:
                self.trailing_sl = new_trail

    def effective_sl(self) -> float:
        if self.trailing_sl and self.trailing_sl > self.sl:
            return self.trailing_sl
        return self.sl

    def close(self, exit_price: float, reason: str):
        self.exit_price  = exit_price
        self.exit_time   = datetime.now(IST)
        self.exit_reason = reason
        self.pnl         = round((exit_price - self.entry_price) * self.quantity, 2)

# ─── Daily Summary ────────────────────────────────────────────────────────────
def print_daily_summary(trades: list[Trade], mode_label: str):
    log("=" * 55)
    log(f"  END-OF-DAY SUMMARY  [{mode_label}]")
    log("=" * 55)
    total_pnl = 0.0
    wins = losses = 0
    for i, t in enumerate(trades, 1):
        if t.exit_price is None:
            continue
        pnl_str = f"+{t.pnl:.2f}" if t.pnl >= 0 else f"{t.pnl:.2f}"
        log(f"  Trade {i}: {t.option_type} {t.strike} | "
            f"Entry {t.entry_price:.2f} → Exit {t.exit_price:.2f} | "
            f"PnL: ₹{pnl_str} | Reason: {t.exit_reason}")
        total_pnl += t.pnl
        if t.pnl >= 0:
            wins += 1
        else:
            losses += 1
    log("-" * 55)
    log(f"  Total Trades : {len(trades)}")
    log(f"  Wins / Losses: {wins} / {losses}")
    log(f"  Total PnL    : ₹{total_pnl:+.2f}")
    log("=" * 55)
    emit({
        "status": "done",
        "pnl": round(total_pnl, 2),
        "result": {
            "total_trades": len(trades),
            "wins": wins,
            "losses": losses,
            "total_pnl": round(total_pnl, 2),
            "mode": mode_label,
        },
        "message": f"Day complete | PnL ₹{total_pnl:+.2f} | {wins}W {losses}L"
    })

# ─── Main Loop ────────────────────────────────────────────────────────────────
def main():
    mode_label = "LIVE" if LIVE else "PAPER"
    log(f"Starting Nifty EMA Strategy | Mode: {mode_label} | Lots: {LOTS}")
    emit({"status": "running", "pnl": 0, "message": f"Strategy started [{mode_label}]"})

    if any(not value or value.startswith("{{") for value in (CLIENT_ID, ACCESS_TOKEN)):
        log("Credentials are still placeholders; configure Dhan client ID and access token before running.")
        emit({"status": "failed", "message": "Dhan credentials are not configured"})
        return
    if LOTS < 1:
        log(f"Invalid lots value: {LOTS}; expected a positive integer.")
        emit({"status": "failed", "message": "Invalid lot count"})
        return

    security_df = get_security_list()
    if security_df is None:
        log("Cannot load security master — aborting.")
        emit({"status": "failed", "message": "Security master load failed"})
        return

    trades: list[Trade]      = []
    active_trade: Trade | None = None
    daily_pnl    = 0.0
    trade_count  = 0
    signal_fired_candle = None

    while True:
        now = datetime.now(IST)

        # ── Auto-shutdown at 15:30 ──────────────────────────────────────────
        if (now.hour, now.minute) >= (15, 30):
            log("15:30 IST — shutting down.")
            break

        # ── Force square-off at SQUAREOFF_TIME ─────────────────────────────
        if active_trade and (now.hour, now.minute) >= SQUAREOFF_TIME:
            if LIVE:
                order_id = place_order(active_trade.security_id, "SELL", active_trade.quantity)
                if order_id is None:
                    report_unconfirmed_order("Square-off SELL", None)
                    return
                exit_price = get_order_fill_price(order_id)
                if exit_price is None:
                    report_unconfirmed_order("Square-off SELL", order_id)
                    return
            else:
                exit_price = fetch_ltp(active_trade.security_id, "NSE_FNO")
                if exit_price is None:
                    log("Cannot paper square-off: option LTP is unavailable; retrying.")
                    time.sleep(POLL_INTERVAL)
                    continue
            active_trade.close(exit_price, "TIME_EXIT")
            daily_pnl += active_trade.pnl
            trade_count += 1
            trades.append(active_trade)
            log(f"[{mode_label}] TIME EXIT: {active_trade.option_type} {active_trade.strike} "
                f"@ {exit_price:.2f} | PnL: ₹{active_trade.pnl:+.2f}")
            emit({"status": "running", "pnl": round(daily_pnl, 2),
                  "message": f"Time exit | PnL ₹{daily_pnl:+.2f}"})
            active_trade = None

        # ── Monitor active trade ────────────────────────────────────────────
        if active_trade:
            ltp = fetch_ltp(active_trade.security_id, "NSE_FNO")
            if ltp:
                active_trade.update_trailing(ltp)
                eff_sl = active_trade.effective_sl()
                reason = None
                unrealised = round((ltp - active_trade.entry_price) * active_trade.quantity, 2)
                if daily_pnl + unrealised <= -MAX_DAILY_LOSS:
                    reason = "DAILY_LOSS_LIMIT"
                elif ltp <= eff_sl:
                    reason = "SL_HIT"
                elif ltp >= active_trade.target:
                    reason = "TARGET_HIT"

                if reason:
                    if LIVE:
                        order_id = place_order(
                            active_trade.security_id, "SELL", active_trade.quantity
                        )
                        if order_id is None:
                            report_unconfirmed_order(reason + " SELL", None)
                            return
                        exit_price = get_order_fill_price(order_id)
                        if exit_price is None:
                            report_unconfirmed_order(reason + " SELL", order_id)
                            return
                    else:
                        exit_price = ltp
                    active_trade.close(exit_price, reason)
                    daily_pnl += active_trade.pnl
                    trade_count += 1
                    trades.append(active_trade)
                    log(f"[{mode_label}] {reason}: {active_trade.option_type} "
                        f"{active_trade.strike} @ {exit_price:.2f} | "
                        f"PnL: ₹{active_trade.pnl:+.2f} | Day PnL: ₹{daily_pnl:+.2f}")
                    emit({
                        "status": "running",
                        "pnl": round(daily_pnl, 2),
                        "position": None,
                        "message": f"{reason} | PnL ₹{daily_pnl:+.2f}"
                    })
                    active_trade = None
                else:
                    emit({
                        "status": "running",
                        "pnl": round(daily_pnl + unrealised, 2),
                        "position": {
                            "symbol": f"NIFTY {active_trade.strike} {active_trade.option_type}",
                            "qty": active_trade.quantity,
                            "avg_price": active_trade.entry_price,
                            "ltp": ltp,
                            "pnl": unrealised,
                        },
                        "message": f"In trade | LTP {ltp:.2f} | SL {eff_sl:.2f} | TGT {active_trade.target:.2f}"
                    })

            time.sleep(POLL_INTERVAL)
            continue

        # ── Entry logic ─────────────────────────────────────────────────────
        if (now.hour, now.minute) < ENTRY_START or (now.hour, now.minute) > ENTRY_END:
            time.sleep(POLL_INTERVAL)
            continue

        if trade_count >= MAX_TRADES:
            time.sleep(POLL_INTERVAL)
            continue

        if daily_pnl <= -MAX_DAILY_LOSS:
            log(f"Daily loss limit ₹{MAX_DAILY_LOSS} hit — no more trades today.")
            emit({"status": "idle", "pnl": round(daily_pnl, 2),
                  "message": "Daily loss limit reached"})
            time.sleep(60)
            continue

        df = fetch_intraday_candles()
        if df is None or len(df) < EMA_PERIOD + 1:
            time.sleep(CANDLE_POLL_INTERVAL)
            continue

        # Use second-to-last (confirmed closed) candle as the anchor
        confirmed_candle_ts = df["timestamp"].iloc[-2]

        if signal_fired_candle == confirmed_candle_ts:
            time.sleep(CANDLE_POLL_INTERVAL)
            continue

        signal = compute_ema_signal(df)
        if signal is None:
            log(f"No signal | candles={len(df)} | "
                f"close={df['close'].iloc[-2]:.2f} ema={df['close'].ewm(span=EMA_PERIOD,adjust=False).mean().iloc[-2]:.2f}")
            signal_fired_candle = confirmed_candle_ts   # mark as checked
            time.sleep(CANDLE_POLL_INTERVAL)
            continue

        signal_fired_candle = confirmed_candle_ts
        log(f">>> SIGNAL DETECTED: {signal} at candle {confirmed_candle_ts}")

        # ── Spot price ──────────────────────────────────────────────────────
        spot = fetch_ltp(NIFTY_SECURITY_ID, NIFTY_SEGMENT)
        log(f"Spot LTP: {spot}")
        if spot is None:
            log("Could not fetch Nifty spot — skipping signal.")
            time.sleep(POLL_INTERVAL)
            continue

        strike = get_itm_strike(spot, signal)
        expiry = get_nearest_weekly_expiry(security_df, signal)
        if expiry is None:
            log("Could not determine expiry — skipping.")
            time.sleep(POLL_INTERVAL)
            continue

        log(f"Looking up: NIFTY {strike} {signal} expiry={expiry}")
        sec_id, lot_sz = find_option_security(security_df, strike, signal, expiry)
        if sec_id is None:
            log(f"Security not found for NIFTY {strike} {signal} {expiry} — skipping.")
            # Print sample rows to debug column names
            log(f"Security master columns: {list(security_df.columns)}")
            sample = security_df[security_df.columns[:6]].head(3).to_dict(orient="records")
            log(f"Security master sample: {sample}")
            time.sleep(POLL_INTERVAL)
            continue

        quantity = LOTS * lot_sz

        # ── Option LTP ──────────────────────────────────────────────────────
        log(f"Fetching option LTP for secId={sec_id} segment=NSE_FNO")
        option_ltp = fetch_ltp(sec_id, "NSE_FNO")
        if option_ltp is None or option_ltp <= 0:
            log(f"Option LTP unavailable for secId={sec_id} — skipping entry.")
            time.sleep(POLL_INTERVAL)
            continue

        log(f"SIGNAL: {signal} | Spot {spot:.2f} | Strike {strike} | "
            f"Expiry {expiry} | Option LTP {option_ltp:.2f} | Qty {quantity}")

        # ── Place order / paper fill ────────────────────────────────────────
        entry_price = option_ltp
        if LIVE:
            oid = place_order(sec_id, "BUY", quantity)
            if oid is None:
                report_unconfirmed_order("Entry BUY", None)
                return
            filled = get_order_fill_price(oid)
            if filled is None:
                report_unconfirmed_order("Entry BUY", oid)
                return
            entry_price = filled
            log(f"[LIVE] BUY {quantity} NIFTY {strike} {signal} @ {entry_price:.2f}")
        else:
            log(f"[PAPER] BUY {quantity} NIFTY {strike} {signal} @ {entry_price:.2f}")

        active_trade = Trade(
            option_type = signal,
            strike      = strike,
            security_id = sec_id,
            lot_size    = lot_sz,
            entry_price = entry_price,
            quantity    = quantity,
            entry_time  = now,
        )
        emit({
            "status": "running",
            "pnl": round(daily_pnl, 2),
            "position": {
                "symbol": f"NIFTY {strike} {signal}",
                "qty": quantity,
                "avg_price": entry_price,
                "ltp": entry_price,
                "pnl": 0,
            },
            "message": f"[{mode_label}] Entered {signal} {strike} @ {entry_price:.2f}"
        })

        time.sleep(POLL_INTERVAL)

    # ── Close any open trade at shutdown ────────────────────────────────────
    if active_trade:
        if LIVE:
            order_id = place_order(active_trade.security_id, "SELL", active_trade.quantity)
            if order_id is None:
                report_unconfirmed_order("Shutdown SELL", None)
                return
            ltp = get_order_fill_price(order_id)
            if ltp is None:
                report_unconfirmed_order("Shutdown SELL", order_id)
                return
        else:
            ltp = fetch_ltp(active_trade.security_id, "NSE_FNO")
            if ltp is None:
                log("Cannot paper close at shutdown: option LTP is unavailable.")
                emit({"status": "failed", "message": "Final option LTP unavailable"})
                return
        active_trade.close(ltp, "SHUTDOWN_EXIT")
        daily_pnl += active_trade.pnl
        trades.append(active_trade)
        log(f"[{mode_label}] SHUTDOWN EXIT: {active_trade.option_type} "
            f"{active_trade.strike} @ {ltp:.2f} | PnL: ₹{active_trade.pnl:+.2f}")

    print_daily_summary(trades, mode_label)

# ─── Entry Point ─────────────────────────────────────────────────────────────
if __name__ == "__main__":
    main()
