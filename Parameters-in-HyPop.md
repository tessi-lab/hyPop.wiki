This page explains all you need to know about how parameters and values works in HyPop. This knowledge will help you make better use of HyPop in your project.  

## Parameter vs Value 

HyPop's architecture separates the notion of parameter and value. A parameter can be view as a set (of a finite or infinite size) of values. In HyPop the parameters are represented by the abstract class called _InputParameter_, and all its subclasses representing the different types of parameters. The values are represented by the class _ExecutionParameter_. 

## Types of parameters

There are 3 main types of parameters in HyPop : intervals, nominative parameters and boolean parameters. 

### Intervals

Intervals represent a set of numbers (real or natural), ordered, and bounded. In HyPop they are two types of intervals : real intervals (class _ContinuousInterval_), bounded by two _double_ values,  and integer intervals (class _IntegerInterval_) bounded by two _int_ values. 

This difference is made because between two values of a continuous interval there is an infinity of values (actually, with the computer representation of numbers there is only a lot). Whereas in integer intervals there is only a finite number. This point is important in values selection during an HyPop execution. 

### Nominative parameters

A nominative parameter is the simplest parameter in HyPop : it is a set of fixed values of anything. It can be a set of _String_, numbers, or any Java object or enumeration. In HyPop a nominative parameter is represented by the class _NominativeInputParameter_. 
All the possible values are specified at the beginning of the execution.

### Boolean parameters

Contrary to what you might think, a boolean parameter is not a nominative parameter with two values. A boolean parameter represents a parameter that can be added or not to the execution. In some executions, this parameter adds a values to the execution. 

This parameter is very useful when you have to work with a list of things, and shen an element of the list can exist or not. 

In HyPop this parameter is represented by the class _InputBooleanParameter_. 


## Parameter dependence

In some hyperparameter optimization problems, we must find the correct algorithm to solve the problem. And between one algorithm and other, there are different parameters. HyPop allows you to work with these problems, and create relations between the values of some parameters and another parameters. So that, depending on the value of a given parameter, some other parameters will be considered. 

To do this, look at the methods addRelation of _InputParameterSet_ class. 

## Filtering values

It is also possible to filter some of the possible values of a parameter. This can be done with the method setExecParmasFilterConfig in the ExecutionConfig, calling the method setExecParmasFilterConfig on your implementation of the interface ExecParametersFilter. 
Some standard filters can be found in the class StandardFilters. 