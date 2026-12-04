# Statistical Arbitrage: Pairs Trading ING vs. ABN AMRO

A small Python script that tests whether two Dutch bank stocks, **ING Groep (INGA.AS)** and **ABN AMRO (ABN.AS)**, are cointegrated, builds the spread between them, and prints a mean-reversion trading signal based on the spread's rolling z-score.

## The idea

ING and ABN AMRO are both large Dutch banks, so they're exposed to many of the same drivers: Dutch and euro-area interest rates, the mortgage market, and regulation. If their prices are **cointegrated**, a linear combination of them (the *spread*) is stationary. That means it tends to revert to its mean, even though each price on its own wanders like a random walk.

A pairs trade bets on that reversion:

- When the spread is unusually **low**, buy ING and sell ABN AMRO (buy the spread).
- When the spread is unusually **high**, sell ING and buy ABN AMRO (short the spread).
- When the spread returns to normal, close the position.

## Method

1. **Data.** Daily adjusted closing prices for `INGA.AS` and `ABN.AS` from Euronext Amsterdam, 1 Jan 2023 to 1 Jan 2026, downloaded with `yfinance`.

2. **Cointegration test.** An Engle-Granger test (`statsmodels.tsa.stattools.coint`). A p-value below 0.05 rejects "no cointegration", so it's evidence that the pair is suitable for mean-reversion trading.

3. **Hedge ratio and spread.** OLS regression of ING on ABN AMRO:

   ```
   ING_t = α + β · ABN_t + ε_t
   spread_t = ING_t − (β · ABN_t + α)
   ```

   β is the hedge ratio, which says how many ABN AMRO shares offset one ING share.

4. **Z-score.** The spread is standardised with a 21-trading-day (about 1 month) rolling mean and standard deviation:

   ```
   z_t = (spread_t − mean_21(spread)) / std_21(spread)
   ```

5. **Signal.** Based on the latest z-score:

   | Condition | Signal | Meaning |
   |---|---|---|
   | z < −1.5 | BUY SPREAD | ING looks cheap relative to ABN AMRO |
   | z > +1.5 | SHORT SPREAD | ING looks expensive relative to ABN AMRO |
   | otherwise | NEUTRAL / HOLD | spread within its normal range |

## How to run

```bash
pip install yfinance pandas numpy statsmodels
python pairs_trading.py
```

The script prints:

- the cointegration p-value;
- the latest date and rolling z-score;
- the trading signal for that date;
- the z-score for the last 5 trading days.

## Limitations

This is a first version. It generates a signal for today and does not test whether the strategy would have made money. Known issues:

- **Look-ahead in the hedge ratio.** β is estimated on the full 2023–2025 sample and then applied to every day in that sample. The rolling z-score only uses past data, but the spread itself already contains future information.
- **Signal isn't gated on the test.** The script prints a buy or sell signal even when the cointegration p-value is above 0.05, which is exactly when the mean-reversion assumption isn't supported.
- **No backtest.** There's no P&L, Sharpe ratio, drawdown, trade count or transaction cost estimate, so profitability is untested.
- **One pair, chosen in advance.** Only a single pair is tested. Screening many pairs would need a correction for multiple testing.
- **Static relationship.** β is assumed constant over three years. Bank pairs can drift apart after mergers, restructuring or bank-specific news.
- **Price levels, not log prices.** The regression uses raw prices. Log prices give a hedge ratio that is more stable as price levels change.
- **No exit or stop-loss rule.** The script signals entries only, and there is no rule for when to close a trade or cut a losing one.

## Next steps

- [ ] Walk-forward design: estimate β and test cointegration on a formation window, then trade only on the following, unseen window
- [ ] Full backtest with exit at z = 0, a stop-loss, and transaction costs
- [ ] Johansen test and a screen across more sector pairs
- [ ] Model the spread as an Ornstein-Uhlenbeck process to estimate its half-life and set the rolling window from it
- [ ] Time-varying hedge ratio with a Kalman filter

## Tools

Python · pandas · NumPy · statsmodels · yfinance
