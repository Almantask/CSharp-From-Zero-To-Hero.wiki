# Every program in a nutshell
A program is simply a set of instructions that get compiled and converted to machine code, which then are executed and put to use to solve a specific problem. Instructions essentially are functions (actions) and variables (data).

# Visual Studio
[[images/Lesson1/Solution.png]]
In the image above you see a view that will show up on the right side (by default) when you open your first Visual Studio project. In .NET, a solution (marked as 1 in illustration) is a container for all files needed that your program is made of. Solution doesn't contain files for your program by itself- that is done by projects. Solutions are made of projects (marked as 2 in illustration).  Project is like a module (or a layer) for a full program, which provides functionality for some part of it. Projects are made of different files, but for now, we will focus .cs file. In order for code to be compiled as C# code, it needs to be put in .cs files (marked as 3 in illustration).
## How to run an application?
[[images/Lesson1/Run.png]]
In order to run an application, we first need an executable type of project. The most simple type of executable is a console application. In order to run it, you first need to select a project you want to run (marked as 1 in illustration) and hit the run button (marked as 2 in illustration). As an alternative to run button, you can press F5.
# Variables
Variables are essentially data. It's hard to imagine a program which could exist without any. For a variable to be meaningful, it needs to have 3 things:  
* Type- what kind of data can a variable hold? There are 3 primitive variable categories: numbers, text and logical.
* Name- how will we refer to a variable? Can only be made of [aA-zZ], _, @, [0-9]. 
* Value- what data does the variable hold?   
You can declare a variable without a value, but C# compiler won't let you use it, because it has no value (is not initialized). Example of such error can be seen in the image below.  
[undefined]
## Numbers
Number types are divided into two groups. Whole numbers and numbers with a fraction.
### Whole numbers
| Type     |   Bits  |  Min value             |      Max value     :|
|----------|:-------:|-----------------------:|--------------------:|
| byte     |    8    |         0              |      255:           |
| short    |    16   |      -32 768           |    32,767           |
| int      |    32   |    -2 147 483 648      |  2 147 483 648      |
| long     |    64   |    -9x10<sup>18</sup>  | -9x10<sup>18</sup>  |
Default is int.  

Note: Most whole number types have unsigned versions of them, which double their size. For example, short is 32 767 max value, but ushort is 65 535, however, min value of ushort is 0 (no negative.
### Floating point numbers (numbers with fraction)
| Type     |   Bits  |  Value                                              |   symbol  :|
|----------|:-------:|----------------------------------------------------:|-----------:|
| float    |    32   |  ±1.5 x 10<sup>−45</sup> to ±3.4 x 10<sup>38<sup>   |     f      |
| double   |    64   |  ±1.5 x 10<sup>−45</sup> to ±3.4 x 10<sup>38</sup>  |     d      |
| deciaml  |    128  |  ±1.5 x 10<sup>−45</sup> to ±3.4 x 10<sup>38</sup>  |     m      |
Default is double.  

Note: if you want to declare a variable as float or decimal, you will need to explicitly say so by either:  
A: using type symbol (float f = 2.0f)  
B: casting (float f = (float) 2.0;  
*Important*: for money or scientific calculations use decimal.  
## Text
Char- is a single symbol. In order to store  a string use single quotes ('')
String- is many symbols. In order to store a string use double quotes ("").

Note: you cannot store an empty character (''- won't compile), but you can store an empty string.
## Logical
bool is a logical type. It can be either true or false. Logical variables drive logical statements, but about that in later lessons.
# Arithmetics
## Addition results
| Type1    |   Type2 |  Result type  :|
|----------|:-------:|---------------:|
| byte     |   int   |      int       |
| char     |   char  |      int       |
| char     |   int   |      int       |
| string   |  string |    string      | 
| string   |   char  |    string      |
| string   |   long  |    string      |
## Substraction

## Division

## Multiplication

# Console

## Write

## Read

# Homework
