This page explains all you need to understand how parameters and values work in HyPop. Understanding it, will make use HyPop in your problem easier for you.  

## Parameter vs Value 

HyPop's architecture separates the notion of parameter and value. A parameter can be view as a set (of a finite or infinite size) of values. In HyPop the parameters are represented by the abstract class called _InputParameter_, and all his subclasses representing the different types of parameters. The values are represented by the class _ExecutionParameter_. 

## Types of parameters

They are 3 main types of parameters in HyPop : intervals, nominative parameters and boolean parameters. 

### Intervals
 Intervals represent a set of numbers (real or natural), ordered, and bounded. In HyPop they are two types of intervals : real intervals (class _ContinuousInterval_), bounded by two double values,  and integer intervals (class _IntegerInterval_) bounded by two _int_ values. 

 This difference is made because between two values of a continuous interval there is an infinity of values ( well, with the computer representation of numbers there is only a lot). But in integer intervals there is only a finite number. This point is important in values selection during an HyPop execution. 

### Nominative parameters

A nominative parameter is the simpler parameter in HyPop : it is a set of fixed values of anything. It can be a set of _String_, numbers, or any Java object or enumeration. In HyPop a nominative parameter is represented by the class _NominativeInputParameter_. 
All the possible values are indicate and the beginning of the execution, and there is not a relation between each value. 

### Boolean parameters

No, a boolean parameter is not a nominative parameter with two values. A boolean parameter represents a parameter that can be added or not to the execution. In some executions, this parameter adds a values to the execution, an in others not. 

This parameter is very useful when you have to work with a list of something, and an element of the list can exist or not. 

In HyPop this parameter is represented by the class _InputBooleanParameter_. 


## Parameter dependence

In some hyperparameter optimization problems, we must found the correct algorithm to solve the problem. And between one algorithm and other, there are different parameters. HyPop allows you to work with these problems, allowing to create relations between the values of some parameters and another parameters. So that, depending on the value of a given parameter, some other parameters will be consider. 

To do this, look at the methods addRelation of _InputParameterSet_ class. 

## Filtering values

It is also possible to filter some of the possible values of a parameter. This con be done with the method setExecParmasFilterConfig in the ExecutionConfig, calling the method setExecParmasFilterConfig on your implementation of the interface ExecParametersFilter. 
Some standard filters can be found in the class StandardFilters. 