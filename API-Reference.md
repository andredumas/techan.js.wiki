> [Wiki](Home) ▸ **API Reference**

_This is WIP: Comment and vote for this on issue [#1](../issues/1), otherwise I'll be focusing on new features and enhancements._

Everything in TechanJS is scoped under the `techan` namespace.

TechanJS uses [[semantic versioning|http://semver.org]]. You can find the current version of TechanJS as `techan.version`.

See one of:

* [Data Structures](#data-structures) - required data structures for [plots](#plots).
* [Plots](#techanplot-plots) - plots render and visualise the supplied data
* [Scales](#techanscale-scales) - convert between data and visual encodings

## [Data Structures](Data-Structures)

* [[OHLC & Volume|Data-Structures#ohlc--volume]]
* [[Moving Averages|Data-Structures#moving-averages]]
* [[MACD|Data-Structures#macd]]
* [[RSI|Data-Structures#rsi]]
* [[Axis Annotations|Data-Structures#axis]]
* [[Support & Resistance|Data-Structures#supstance]]
* [[Trendline|Data-Structures#trendline]]

## [techan.plot (Plots)](Plots)

### [[Data Plots]]

* [[techan.plot.candlestick|Data-Plots#candlestick]] - construct a candlestick.
* [[techan.plot.ema|Data-Plots#exponential-moving-average]] - construct a Exponential Moving Average.
* [[techan.plot.sma|Data-Plots#simple-moving-average]] - construct a Simple Moving Average.

### [[Annotations|Annotation-Plots]]

* [[techan.plot.axisannotation|Annotation-Plots#axisannotation]] - construct a axisannotation.

### [[Interactive|Interactive-Plots]]

* [[techan.plot.crosshair|Interactive-Plots#crosshair]] - construct a crosshair.

## [techan.scale (Scales)](Scales)

### [[Finance Time Scales]]

* [[techan.scale.financetime|Finance Time Scales]] - construct a finance time scale.

## [[Plot Scale Factories]]

* [[techan.scale.plot.time|Plot-Scale-Factories#time]] - construct and initialise a [[techan.scale.financetime|Finance-Time-Scales]] scale.
