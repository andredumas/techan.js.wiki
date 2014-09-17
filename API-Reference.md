> [Wiki](Home) ▸ **API Reference**

_This is WIP: Comment and vote for this on issue [#1](../issues/1), otherwise I'll be focusing on new features and enhancements._

Everything in TechanJS is scoped under the `techan` namespace.

TechanJS uses [[semantic versioning|http://semver.org]]. You can find the current version of TechanJS as `techan.version`.

See one of:

* [Data Structures](#data-structures) - required data structures for [plots](#plots).
* [Plots](#plots) - plots render and visualise the supplied data
* [Scales](#scales) - convert between data and visual encodings

## [Data Structures](Data-Structures)


## [techan.plot (Plots)](Plots)

* [[techan.plot.axisannotation|Plots#axisannotation]] - construct a axisannotation.
* [[techan.plot.candlestick|Plots#candlestick]] - construct a candlestick.
* [[techan.plot.crosshair|Plots#crosshair]] - construct a crosshair.
* [[techan.plot.ema|Plots#exponential-moving-average]] - construct a Exponential Moving Average.
* [[techan.plot.sma|Plots#simple-moving-average]] - construct a Simple Moving Average.

## [techan.scale (Scales)](Scales)

* [[techan.scale.financetime|Scales#financetime]] - construct a finance time scale.

### [techan.scale.plot (Scale Factories)](Factories)

* [[techan.scale.plot.time|Scale-Factories#time]] - construct and initialise a [[techan.scale.financetime|Scales#financetime]] scale and initialise with the data passed.
