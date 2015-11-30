### AlgebraParser

## Introduction
AlgebraParser is a Java library to convert a mathematical expression from text format into an usable object format. Sounds weird? Well then checkout the following illustration.

## Illustration
We are writing a program which wants to calculate x times 2. The x is a variable which can be replaced at runtime by another number. We are writing to the console:

_x*2_

While this only representates some useless text containing only 3 characters, AlgebraParser creates an object with 3 properties: **Number 1**, **Operation** and **Number 2**.
The given mathematical expression would be parsed as followed:

_Reading first symbol -> x -> x is a variable -> **Number 1** is a variable_

_Reading second symbol -> * -> * is an operation -> **Operation** is a multiplication_

_Reading third symbol -> 2 -> 2 is a number -> **Number 2** is 2_

The result would be an _AObject_ which contains a method called _getResult_. This methods takes a real number as an argument, calculating the result of this mathematical expression by replacing x by this real number.
This is a basic example to understand what this library does. There are a lot more complex tasks and structures this parser can do. Feel free to explore this library!