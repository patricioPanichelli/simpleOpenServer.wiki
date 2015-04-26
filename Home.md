> **Wiki**

> [Wiki](Home) ▸ **API Reference**

This is the Home for the Simple Open Server documentation.

See one of:

* [prosperCalculation](#prosperCalculation) - calculation Object to work with Prosper Calculations
* [Vectors](#vectors) - How to create & work with vectors

## [prosperCalculation](prosperCalculation)

The Prosper calculation object is used to make calculations in any of the main modules of PROSPER: Gradient Calculation, System Calculation, IPR, or VLP.

### Properties

* [.calculationType](prosperCalculation#calculationType) - Choose the calculation type
* [.useRawVal](prosperCalculation#useRawVal) - Use raw values in getter/setter methods
* [.otherProperty](prosperCalculation#otherProperty) - another property

### Basic Methods

* [.setVal](prosperCalculation#setVal) - set a value
* [.calculate](prosperCalculation#calculate) - make the calculation
* [.solution](prosperCalculation#solution) - get system calculation solution
* [.getRateVector](prosperCalculation#getRateVector) - get a Rate Vector
* [.getDepthVector](prosperCalculation#getDepthVector) - get a Depth Vector

### Regression Methods

* [.find](prosperCalculation#find) - find the value of an input variable that sets an output variable equal to a value
* [.minimize](prosperCalculation#minimize) - minimize an output variable by changing an input variable
* [.maximize](prosperCalculation#maximize) - maximize an output variable by changing an input variable
* [.rateOfChange](prosperCalculation#rateOfChange) - calculate the rate of change of an output variable
* [.match](prosperCalculation#match) - match an output curve to a given set of points by changing an input variable

## [Vectors](Vectors)

All curves are, in fact, vectors. Simple Open Server provides helper methods to work with Vectors and use them in calculations.

* [vectorFromRange( )](Vectors#vectorFromRange) - create a vector out of a range
* [printVector( )](Vectors#printVector) - print a vector into a worksheet
* [Y( )](Vectors#Y) - get the Y value for a given X value
* [dYdX( )](Vectors#dYdX) - get the derivative value for a given X value
* [intersect( )](Vectors#intersect) - find the intersection of two curves
* [sqDiff( )](Vectors#sqDiff) - find the mean square difference between a curve and a set of points
