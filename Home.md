# Change Log
## v0.14.0
* **Estimate** how many candles it'll take to reset RSI to 50, and what price it'll end up at
    - RSI chart displays: current RSI, # candles to reset to 50, estimated price after resetting 
    - e.g. "78.65, 8, 18310.60"
* Add timestamp to messages when an error occurs when making an API request to an exchange
* Fix bug when OBV indicator is added when the max number of candles are displayed in the chart
* Removed version number from README

## v0.13.0
* Moved volume chart to separate class
* Config files now include software version number
* Old config files are automatically updated if new config parameters/settings have been added
* Added command-line option to launch application in fullscreen (and does so on a second monitor if it exists)
* Added setting to control how many candles are in the viewable window at startup
* Fixed mistake in checking timestamps of history data

## v0.12.0
* Added ability to remove indicators via Settings dialog
* Added ability to change additional configuration parameters via Settings dialog that previously required restart and CL options
* Added ability to save/load configurations and change default configuration via Settings dialog
* Fixed bug where application would report a RuntimeError and crash after closing the Settings dialog
* Fixed bug where price candle would drop or create a low wick if there was an error communicating with CoinbasePro
* Fixed bug where Bollingerband and/or Fib-retracement would occasionally reappear on the chart for a brief moment when disabled
* Fixed bug where application would silently exit instead of printing ending messages (after updating matplotlib)
* minor code cleanup and added comments
#### v0.12.1
* Fixed crash that occurs if no exchanges are availabile to communicate with
* Added fill to BollingerBands
* Fixed gridlines not updating or redrawing correctly
* Fixed volume buy ratio text not appearing in the proper position.

## v0.10.0
* Added commandline option to update the chart less often to reduce CPU and fan usage (see --help for details)
* Added a timestamp to the console message that prints when we stop communicating with an exchange after three consecutive failures
* Added ability to remove indicators at runtime by clicking an X that appears on the lower right corner of the axis
* Code refactoring/added comments

## v0.9.0
* Added OBV (On-balance Volume) Indicator
* New method for finding exchanges that were down for some time
* Indicators should no longer use invalid data (i.e. exchange(s) was down for a period)
* Fixed bug when paginating exchange API for extra history for an altcoin (defaulted to BTC for additional API calls)

## v0.8.0
* Added command-line option to specific the ticker symbol of the coin you want to watch (see --help)
* Added Bollinger Band (can toggle with 'B' key)
* Active candle now uses CoinbasePro live ticker endpoint instead of the candlestick endpoint
* Fixed Volume and MACD EMAs and are no longer limited to 200 data points
* Fixed bug where all volume bars were blue if binance server was down for even a single candle
* Fixed division by zero bug if Public Endpoints of the Binance API are active when the exchange is down (no trade volume)
* Code refactoring on LiveBtcTracker.py

## v0.7.0
* Can technically be configured for altcoins by changing the string value of COIN in BTC_API.py (e.g. "BTC" -> "ETH")
* Added function to API class to check if a trading symbol is valid for a particular exchange
* Added diagonal line to connect all fib levels extending from the highest to lowest point
* 24hr volume in console now displays percentage of total volume for each exchange
* Disabled 1w interval for OKEx
* Fixed fib level markers start points
* Fixed bug where all volume bars are blue when application is launched near the start of a new time interval
* Fixed bug that messed up Binance weekly data

## v0.6.0
* Increased limit on amount of history that can be retrieved by paginating exchange APIs (still limited by OKEx max total data limit)
* Using an abstract class for indicators to force implmentation of specific functions
* Display a "loading" message when application is launched
* Full dark mode
* Added fibonacci levels
* Moved color codes (i.e. #cecece) to a Colors class so chart/figure colors can be easily modifed
* Fix graphical bug that occurred when resizing the figure using fast drawing
* Fixed positioning of text for high/low level markers

## v0.5.0
* Added timestamp with date and time to display string when cursor is on a candle
* Added time remaining in current candle to the title string
* Include CoinbasePro data in candlestick chart (I forget why I disabled it before)
* Error check when retrieving 24 hour volume at start
* Error check when retrieving live ticker
* Fixed bug if CoinbasePro was down but still tried to retrieve live ticker
* Fixed bug when new volume bar is created while showing volume breakdown (all exchanges ended up the same color)
* Fixed CoinbasePro candlestick data was out of order
* Fixed volume string being placed too high when panning the chart
* Fixed High/Low marking lines to correctly set based on the current viewing window, not the full data
#### v0.5.3
* Fixed bug where the previous candle, volume bar, and macd bar would disappear when a new one was created
* Fixed bug where cursor text (when you mouse over a candle) shifts out of place when zooming or panning
* Fixed bug where chart objects and bounds of y-axis are occasionally messed up on launch
* Fixed bug where one or more exchange is labeled as having a "period of downtime" when the application is launched within ~10 seconds of a new time interval starting
* Implemented the faster drawing for the volume breakdown by exchange
* Prevent live ticker text from being (physically) placed too high on the plot
* Fixed bounds of y-axis on MACD chart
* minor code cleanup and reorganization

## v0.4.0
* Added RSI indicator
* Moved indicators to their own classes to a separate file so it's more modular
* Changed the zooming and panning behavior slightly
* Main program only needs to call update() on the chart object once instead of an update() and draw() call for every plot (price, volume, each indicator)

## v0.3.0
* Window now has panning
* Scrolling zooms faster at larger time ranges
* Higher time frames no longer ignore certain exchanges thinking they had downtime
* Now handles case if API returns fewer candles than requested
* Calculating EMAs no longer excludes the last exchange (unless it's CoinbasePro)
* Moved the shifting of CoinbasePro data into correctData() function
* Updates CoinbasePro live price sooner on start so chart title isn't as delayed
* Disabled 1w interval for Bitfinex because their week starts on Wednesdays
* Removed some commented out code

## v0.2.1
### Additions
* Scroll on the chart to zoom in or out
* Resized subplots for a more appropriate layout
### Misc Changes
* --history and --num_intervals command-line arguments are no longer needed
* Volume and MACD charts no longer update every bar, only most recent bar
* Reorganized some functions in the CandlestickChart class
### Bug Fixes
* Removes duplicate entries from Gemini if their server goes down
* Window no longer forces itself to front when not minimized

## v0.1.0
Initial commit
