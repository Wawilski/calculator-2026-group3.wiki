# Installation and Execution

## Prerequisites

* You will need to have a running version of Java 25 on your machine in order to be able to compile and execute this code, although it is also backward compatible with earlier versions of Java.
* You will need to have a running version of Maven, since this project is accompanied by a pom.xml file so that it can be installed, compiled, tested and run using Maven.

## Installation and testing instructions

* Upon first use of the code in this repository, you will need to run
```bash
mvn clean install
```
This ensures that all required project dependencies (e.g. for Java, JUnit, Cucumber, and Maven) will be downloaded and installed locally.

* Then you can compile the source code using
```bash
mvn compile
```
* Once the code is compiled, you can execute the main class of the Java code using
```bash
mvn exec:java
```
* The tests and BDD scenarios are executable with Maven using
```bash
mvn test
```

* Note that the tests are also executed when you do a "mvn install". It is possible to skip those tests by providing an extra parameter. For details of more advanced uses of Maven, please refer to its official documentation https://maven.apache.org/guides/.

# Command Line Interface (CLI)

* To run the CLI use the following command

```bash
mvn exec:java -Dexec.args="--cli"
```
## CLI common commands

These are the special commands usable in the CLI:
* To show all the possible commands and their purpose
```bash
calculator> help
```
* To set the decimal precision of Real and Complex numbers (min: 0, max: 16) 
```bash
calculator> set-precision <[0-16]>
```
* To set the angle unit to radians (false) or degree (true)
```bash
calculator> degree <true | false>
```
* To display a short demo with examples using the calculator
```bash
calculator> demo
```
* To quit the CLI
```bash
calculator> exit
```

## CLI inputs

* The CLI accepts different notation of mathematical expressions
  * Infix notation : `1 + 2`
  * Prefix notation with commas and parenthesis : `+ (1,2)`
  * Prefix notation with spaces (and parenthesis): `+ 1 2`, `+ (1 2 3)`
  * Postfix notation with commas and parenthesis : `(1,2) +`
  * Postfix notation with spaces : `1 2 +`, `(1 2 3) +`
* /!\ We can't use two notation at once
```bash
calculator> ((1,2) +, 1 2 +) *
Invalid mathematical expression
```
* The CLI accepts the elementary operations:
  * Addition : `1+2`
  * Subtraction : `1-2`
  * Multiplication : `1*2`
  * Division : `1/2`
  * Exponentiation : `1**2`

* The CLI accepts multiple functions:
  * Sine, Asine, Hyperbolic Sine : `sin(pi)`, `asin(0)`,`sinh(0)`
  * Cosine, Acosine, Hyperbolic Cosine : `cos(pi)`, `cos(0)`,`cosh(0)`
  * Tangent, Atangent, Hyperbolic Tangent : `tan(pi)`, `atan(0)`,`tanh(0)`
  * Square Root : `sqrt(4)`
  * Absolute value : `abs(-2)`
  * Neperian Logarithm : `ln(e)`
  * Base chosen Logarithm : `log(4,2)`, where 2 is the log base 

* The CLI accepts mutliple number categories:
  * Integer Numbers : `42`, `0`, `-67`
  * Rational Numbers (will always be simplified) : `5/7`, `4/2` will become after interpretation `2/1`
  * Real Numbers : `1.0`, `4.66967`, `-3.12`, `-2E10`
  * Complex Numbers : `1.0 + 5.125i`

* Multiple number constants too:
  * Pi, with the value given by Math.PI: `pi`
  * $\varphi$ (Phi), with the value given by $\frac{1 + \sqrt{5}}{2}$: `phi`
  * The eulerian number, e, given by Math.E: `e`
# GUI 
The web-based graphical interface allows you to use the online calculator. It features a keypad for basic mathematical operations, a scientific keypad, and a results display.

## The basic interface consists of:
* Display area: the expressions shown here will be calculated
* Numeric and operation keypad: numbers `1` through `9` and the operations/symbols `+` `-` `/` `*` `(` `)` `.` `,`
* Special buttons:
  * `C`: to clear all expressions from the area 
  * `<=` : to delete an expression 
  * `=` : to start the calculation

## The scientific section consists of: 
* Roots and logarithms: `sqrt` , `ln`, `log`
* Trigonometry: `sin` , `cos`, `tan`
* Hyperbolic trigonometry: `sinh`, `cosh`, `tanh`
* Inverse functions: `asin`, `acos`, `atan`
* Other operations: `1/x` , `e^x`, `x²`, `x^y`, `|x|` , `pi`

## Additional settings: 
* Adjust real number precision with Real scale (value between `0` and `16` ).
* Degrees option to switch `angles` to `degrees`.

## Keyboard support:
* All numbers and symbols can be entered via the keyboard 
* The `Enter` key to start the calculation 
* `Backspace` to delete the last character 
* `Escape` to clear the calculation area

## Result display:
There are several lines for the result: 
1. The result 
2. The formatted result 
3. For `infix` , `prefix` , and `postfix` notation 

## Additional information:
* This tool can be used on a `computer` or `phone`.
* The calculator adjusts its size to fit the screen.
* You can show or hide this section by tapping the button. 

# The use of AI

During the implementation of this project, we occasionally used AI, primarily for information retrieval, but also to speed up certain tasks.

AI was used to generate code for trigonometric functions, as well as to apply various functions to complex numbers (sine, cosine, tangent). The goal was to save time in the development of mathematical functions.

We also used it to search for information when we had trouble finding it, for example, for an ErrorListener pattern with ANTLR, because the documentation was unavailable or difficult to access.

Finally, we used it to fix failures during pre-pull-request checks, in order to understand the cause of errors more quickly.

