# Home

This class contains all strategy execution logic and functions; market data and indicators; result data and metrics; and discord plotting functions. It serves as the foundational base strategy object that can be inherited, with it execution logic overridden to create any strategy. These strategies can then be executed by various runner objects (for a back tester, or live execution) and the strategy handle and store store market data, indicators, results and various metrics. 

### Notation rules

* oo → panda frame object start with double lower case letters. → e.g. tf = trade data frame
* l_ → python lists start with l_ → l_orders_open = list of open orders
* settings_ → all settings variables start with this, and are set to an enum value (not all) → e.g. self.setting_slippage_entry= Setting.SLIP_OFF turns slip off.
* _var → underscored variables are internal and generally not meant for access → e.g. _setting_rm_buy = rounding setting for buy orders
* CAPS → strategy variable values are all caps → e.g. self.TOTAL_SHARPE_RATIO_DAILY = daily Sharpe ratio 
* d_ → all data name strings are stored as variables (for intellisense) → e.g. self.d_vwap = "d_vwap"
* var_→ all unique strategy variables start with var_ → e.g. self.var_ema_fast = inputs.get("var_ema_fast",3)
* self.data → is an exeception - all indicator data as a list of numpy vectors for faster operations → e.g. self.data[self.d_vwap]

### TODO

* Create simple buy, and sell order functions. orders should first check open orders list, and close any opposite positions first, before raising new position


# Quick setup
## Instantiation
Import baseStrategy class, and create a new class, inheriting from this base class. All variables for the the strategy should be setup in the init function as shown using the get function, with a input python list. This is necessary to allow instances to have variables modified or changed on creation. 
ensure to call super().__init__(**kwargs) to allow base variables to be modified at instantiation - or alternatively these can be modified last within init for the plot row quantity.

```
from solomander.baseStrategy import Strategy

class OpeningRangeBreakout(Strategy):
    """
    Opening Range Breakout (ORB)
    - Define opening range as the first `OR_PERIOD` NY-session bars each day.
    - Go long when price **crosses above** OR high after the OR is complete.
    - Go short when price **crosses below** OR low after the OR is complete.
    - One trade per day; ATR-based SL/TP.
    """

    def __init__(self, inputs = None, **kwargs):

        # New variables here
        self.var_atr_period          = int(inputs.get("var_atr_period", 14))
        self.var_atr_mult            = inputs.get("var_atr_mult", 1.2)
        self.var_rr                  = inputs.get("var_rr", 2.0)
        self.var_size                = inputs.get("var_size", 1.0)
        self.var_allowed_open_trades = inputs.get("var_allowed_open_trades", 1)
        self.var_ema_fast            = inputs.get("var_ema_fast",3)
        self.var_sma_slow            = inputs.get("var_sma_slow",300)
        self.var_allow_shorts        = inputs.get("var_allow_shorts", True)
        self.var_allow_long        = inputs.get("var_allow_long", True)
        self.var_threshold_max          = inputs.get("var_threshold_max",1200)
        self.var_threshold_min          = inputs.get("var_threshold_min",400)

        # modified variables after init
        super().__init__(**kwargs)
        self._last_trade_day = None  # stores date() of last trade
        self.setting_plot_rows = 5

```

## Update data arrays

The **update_data()** will be called by our runner classes to update data, indicators, variables as needed. It is empty by default and must be overridden.

Anything in here will be called by our backtesting runner to populate our market data/indicator arrays. It is called once every data poll of our live runner. Anything information required for our buy and sell logic to be executed should go in here. Define the data column name first by convection using "d_" notation. This will allow for intellisense of lists later on. Using these name variables, populate new columns within our main pandas dataframe. Any method can be used for this. Commonly pandas_ta, numpy, or talib.abstract can be used. note talib is a compiled wrapper of a c pacakge that isn't installed using pip - setup .dll's are machine specific and tutorials should be used for this. 

```

from solomander.baseStrategy import Strategy
import pandas_ta as pta
import numpy as np
import talib.abstract as ta

class OpeningRangeBreakout(Strategy):

  def update_data(self):
        # variable names
        self.d_atr = f"d_atr_{self.var_atr_period}"
        self.d_ema_fast = f"d_ema_{self.var_ema_fast}"
        self.d_sma_slow = f"d_ema_{self.var_sma_slow}"
        self.d_vwap = "d_vwap"
        self.d_in_ny = "ny"
        self.d_in_asia = "asia"
        self.d_in_london = "london"
        self.d_crosshighs = "d_crosshighs"
        self.d_gradient_crossup = "d_gradient_crossup"
        self.d_gradient_crossdown = "d_gradient_crossdown"
        self.d_gradient_ema = "d_gradient_ema"
        self.d_vwap_ema_cumsum = "d_vwap_ema_cumsum"
        self.d_sma_gradient = "d_sma_gradient"
        self.d_bull_threshold = "d_bull_thres"
        self.d_bear_threshold = "d_bear_thres"
       
        # data frame columns
        self.df[self.d_atr] = ta.ATR(self.df, timeperiod = self.var_atr_period)
        self.df[self.d_ema_fast] = ta.SMA(self.df, timeperiod = self.var_ema_fast)
        self.df[self.d_sma_slow] = ta.SMA(self.df, timeperiod = self.var_sma_slow)
        self.df[self.d_vwap] = s.vwap(self.df, mode = "daily")

        sessions = s.sessions(self.df)
        self.df[self.d_in_ny] = sessions['NY']
        self.df[self.d_in_asia] = sessions['TKY']
        self.df[self.d_in_london] = s.timeblock(df, start="7:30", end="13:30", tz="UTC")

        self.df["day"] = self.df.index.date
        self.df[self.d_vwap_ema_cumsum] = s.area_between(self.df[self.d_ema_fast], self.df[self.d_vwap])
        self.df[self.d_gradient_ema] = np.gradient(self.df[self.d_ema_fast])
 
        self.df[self.d_gradient_crossup] = pta.cross(self.df[self.d_gradient_ema], pd.Series(0, index = self.df.index))
        self.df[self.d_gradient_crossdown] = pta.cross(pd.Series(0, index = self.df.index), self.df[self.d_gradient_ema])
        self.df[self.d_sma_gradient] = np.gradient(self.df[self.d_sma_slow])
        angle = np.clip(np.degrees(np.arctan(self.df[self.d_sma_gradient])), -60,60)
        self.df[self.d_bull_threshold] = np.interp(angle, [0,60], [self.var_threshold_max, self.var_threshold_min])
        self.df[self.d_bear_threshold] = -self.df[self.d_bull_threshold]

```

## Plots
**plots()** can be called to show candle data. It can be called by our runner objects using .show(). By default it has 2 rows of candle stick data and pnl curve. It should be overridden. 

We use finplot() and custom functions within our visuals.py file to plot. If you wish for more display rows, you must modify self.setting_plot_rows within __init__(). This will increase the axis objects of our self.axs[] array containing each row, that we can use for placing plots into. See below for an example:

```
import solomander as s
import finplot as fplt

class OpeningRangeBreakout(Strategy):
    
     def plots(self):
        
        # ==== graph 1 ===
        s.plot_timeblock(self.df, self.d_in_ny, ax = self.axs[0], color="#e9905462", title=self.d_in_ny )
        s.plot_timeblock(self.df, self.d_in_london,ax = self.axs[0], color="#54e96d62", title=self.d_in_london )
        s.plot_timeblock(self.df, self.d_in_asia, ax = self.axs[0], color="#d854e962", title=self.d_in_asia)
        
        a =fplt.plot(self.df[self.d_vwap], ax=self.axs[0], color="#0004ff", legend=self.d_vwap, style = '--', width=2)
        b = fplt.plot(self.df[self.d_ema_fast], ax=self.axs[0], color="#ff0800", legend=self.d_ema_fast, width=1)
        fplt.plot(self.df[self.d_sma_slow], ax=self.axs[0], color="#00ffff", legend=self.d_ema_fast, width=10)
        fplt.fill_between(a,b,color="#ff080039")

        # === graph 2 ====
        fplt.plot(self.df[self.d_vwap_ema_cumsum], ax=self.axs[1], color="#65d40a", legend=self.d_vwap_ema_cumsum, width=2)
        fplt.plot(self.df[self.d_bull_threshold], ax=self.axs[1], color="#65d40a", legend=self.d_bull_threshold, width=1, style = '--')
        fplt.plot(self.df[self.d_bear_threshold], ax=self.axs[1], color="#d40a0a", legend=self.d_bull_threshold, width=1, style = '--')
      
        fplt.plot(pd.Series(0,index = self.df.index), ax=self.axs[1], color="#000000", legend="", style = '--', width=1)
        fplt.plot(pd.Series(self.var_threshold_max,index = self.df.index), ax=self.axs[1], color="#000000", legend="", style = '--', width=1)
        fplt.plot(pd.Series(-self.var_threshold_max,index = self.df.index), ax=self.axs[1], color="#000000", legend="", style = '--', width=1)
       
        # gradient cross
        fplt.plot(self.df[self.d_gradient_ema], ax=self.axs[2], color="#1e53c5", legend=self.d_gradient_ema, width=1)
        s.plot_signal(self.df[self.d_gradient_crossup], pd.Series(0,self.df.index), ax = self.axs[2], color =  "#00F80C", style="t", width = 1)
        s.plot_signal(self.df[self.d_gradient_crossdown], pd.Series(0,self.df.index), ax = self.axs[2], color =  "#C71010DC", style="o", width = 1)
        fplt.plot(pd.Series(0,index = self.df.index), ax=self.axs[2], color="#000000", legend="ema_vwap", style = '--', width=1)
        
        # === graph 3 ===
        fplt.plot(self.df[self.d_atr], ax=self.axs[3], color="#e74c3c", legend=self.d_atr)


```

## Buy and Sell conditions

**buy_condition()** and **sell_condition()** contain the execution logic for when buys and sells happen. These are empty by default and must be overidden. When they return True, they will respectively **call buy_action()** and **sell_action()**. Note that if **call buy_action(**) and **sell_action()** are empty (these are empty by default), even if a buy/sell condition is triggered, no action occurs. These functions simply send signals for buy/sell actions. The order type, sizing and execution should be handled within **call buy_action()** and **sell_action()**

> [!NOTE]
> only use **self.data[]** when accessing market data/indicator. These are numpy vectors which are much quicker for iterating through. If self.df is used, performance is much slower for iterating through a panda array. self.data is automatically populated using self.df columns defined in **update_data()**. Use our variable names (d_ notation) defined in __init__() so that intellisense will work for autofill convivence. Additionally, Our market data columns will be available with the names 'datetime','open','close','high','low','volume'. Some data sources, such as mt5 will also include, 'spread' and 'real_volume'

> [!NOTE]
> i is a reference to the most recent candle/ indicator data. To reference previous candle data we can use self.data['open'][i-1] to get the previous candles open price. We of course can access any previous candle so long as it doesn't exceed the size of our market data array. For example, self.data[d_vwap][i-10] will give us the vwap value 10 candles prior. 

> [!WARNING]
> self.data["close"][i] will return the latest candle close price. However this will be the current price when a live runner is polling data as the close price is continuously updated to the active trade price. I suggest you avoid using self.data["close"][i], and only use self.data["close"][i-1] to base execution logic off the previous candle close. The reason being that only in this case, will backtests mirror the exact performance of real, live execution. Historical data cannot capture intracandle motion and fakeouts, early exits cannot be tracked and real/live experiment has more reason to vary in performance to backtests. self.data["close"][i] can offer faster live execution, but use with your own discretion.    

```
class OpeningRangeBreakout(Strategy):
   def buy_condition(self, i):
         
        if self.var_allow_long:
            return self.data[self.d_gradient_crossup][i-1] and self.data[self.d_vwap_ema_cumsum][i] > self.data[self.d_bull_threshold][i] and              self.OPEN_TRADES < self.var_allowed_open_trades
        
        else:
            return 0

```

## Buy and sell action

**buy_action()** and **sell_action()** are the functions called when a buy/sell condition is signalled. These are empty by default and must be overridden.

Usually order sizing is handled here. Currently there is only 1 order function available self.buy_bracket() and self.sell_bracket(). These require you to define the stop loss price, and take profit price. 

```
class OpeningRangeBreakout(Strategy):
   def buy_action(self, i):
        self._last_trade_day = pd.Timestamp(self.data['datetime'][i]).date()
        sl = float(self.data[self.d_atr][i]) * float(self.var_atr_mult)
        tp = sl * float(self.var_rr)
        return self.buy_bracket(i, self.var_size, sl_pips=sl, tp_pips=tp, comments="ORB_L")

```


