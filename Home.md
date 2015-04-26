> **Wiki**

> [Wiki](Home) ▸ **API Reference**

This is the Home for the Simple Open Server documentation.

See one of:

* [prosperCalculation](#prosperCalculation) - calculation Object to work with Prosper Calculations
* [Vectors](#vectors) - How to create & work with vectors

## [prosperCalculation](prosperCalculation)

The Prosper calculation object is used to make calculations in any of the main modules of PROSPER: Gradient Calculation, System Calculation, IPR, or VLP.

### Properties

* [prosperCalculation.calculationType](prosperCalculation#calculationType) - Choose the calculation type
* [prosperCalculation.useRawVal](prosperCalculation#useRawVal) - Use raw values in getter/setter methods
* [prosperCalculation.otherProperty](prosperCalculation#otherProperty) - another property

### Basic Methods

* [prosperCalculation.setVal](prosperCalculation#setVal) - set a value
* [prosperCalculation.setVal](prosperCalculation#setVal) - make the calculation
* [prosperCalculation.solution](prosperCalculation#solution) - get system calculation solution
* [prosperCalculation.getRateVector](prosperCalculation#getRateVector) - get a Rate Vector
* [prosperCalculation.getDepthVector](prosperCalculation#getDepthVector) - get a Depth Vector

### Regression Methods

* [prosperCalculation.find](prosperCalculation#find) - find the value of an input variable that sets an output variable equal to a value
* [prosperCalculation.minimize](prosperCalculation#minimize) - minimize an output variable by changing an input variable
* [prosperCalculation.maximize](prosperCalculation#maximize) - maximize an output variable by changing an input variable
* [prosperCalculation.rateOfChange](prosperCalculation#rateOfChange) - calculate the rate of change of an output variable
* [prosperCalculation.match](prosperCalculation#match) - match an output curve to a given set of points by changing an input variable

## [Vectors](Vectors)

All curves are, in fact, vectors. Simple Open Server provides helper methods to work with Vectors and use them in calculations.

### Obtaining Vectors

* [prosperCalculation.match](prosperCalculation#match) - match an output curve to a given set of points by changing an input variable
