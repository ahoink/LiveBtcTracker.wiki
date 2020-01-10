# Change Log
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
