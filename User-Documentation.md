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