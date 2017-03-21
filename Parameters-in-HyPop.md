This page explains all you need to understand how parameters and values work in HyPop. Understanding it it will be more easy the use HyPop in your problem. 

## Parameter vs Value 

HyPop's architecture separates the notion of parameter and value. A parameter can be view as a set (of a finite or infinite size) of values. In HyPop the parameters are represented by the abstract class called InputParameter, and all his subclasses representing the different types of parameters. The values are represented by the class ExecutionParameter. 

## Types of parameters

They are 3 main types of parameters in HyPop : intervals, nominative parameters and boolean parameters. 

### Intervals
 Intervals represent a set of numbers (real or natural), ordered, and bounded. In HyPop they are two types of intervals of numbers : real intervals (class ContinuousInterval), bounded by two double values and integer intervals (class IntegerInterval) bounded by two int values. 

 This difference is made because between two values of a continuous interval there is an infinity of values ( well, with the computer representation of numbers there is only a lot). But in integer intervals there is only a finite number. This point is important in values selection during an HyPop execution. 

### Nominative parameters

A nominative parameter is the simpler parameter in HyPop : it is a set of fixed values of anything. It can be a set of String, numbers, or any Java object or enumeration. In HyPop a nominative parameter is represented by the class NominativeInputParameter. 
All the possible values are indicate and the beginning of the execution, and there is not a relation between each value. 

### Boolean parameters

No, a boolean parameter is not a nominative parameter with two values. A boolean parameter represents a parameter that can be added or not to the execution. In some executions, this parameter adds a values to the execution, an in others not. 

This parameter is very useful when you have to work with a list, and an element of the list can exist or not. 

In HyPop this parameter is represented by the class InputBooleanParameter. 


## Parameter dependence

In some hyperparameter optimization problems, we must found the correct algorithm to solve the problem. And between one algorithm and other, there are different parameters. HyPop allows you to work with these problems, allowing you to create relations between the values of some parameters and another parameters. So that depending on the value of a given parameter, some other values coming from other parameters will be use in the execution. 

To do this, look at the methods addRelation of InputParameterSet class. 

## Filtering values

It is also possible to filter some of the possible values of a parameter, in the main class to the ExecutionConfig, calling the method setExecParmasFilterConfig an implementation of the interface ExecParametersFilter. 
Some standard filters are in the class StandardFilters. 