Testing

## Write, at least the pseudocode of the identified method.

## Identify the variables that must be considered to test the method.

In the program we find these classes with its corresponding attributes:

* **Person**:
  * _boolean isHealthy_
  * _boolean symptoms_
  * _boolean recentContactPositive_
  * _boolean vaccinationCard_
  * _boolean passedCovid_

* **Weather**:
  * _int temperature_
  * _double humidity_
  * _boolean precipitation_: this variables used to be 3(cloudy, rainy and snowy, but as 
I realized that they always took the same values in our values, I decided to n joined them in just one so testing will be easier.

* **Place**:
  * _boolean capacityProblems_: this variable used to be 1: restrictions and capacityExceeded, but I decided to join them in just one for the same reasons as precipitation.


## Identify the test values for each one of the variables previously identified, specifying the  technique used to obtain each of those values).

| Variable              | Type    | Equivalence Partioning                  | Lightweight Boundary Values                                 | HeavyBoundary Values                                                                                        | Error-guessing |
|-----------------------|---------|-----------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|----------------|
| isHealthy             | boolean | [true, false]                           |                                                             |                                                                                                             |                |
| symptoms              | boolean | [true, false]                           |                                                             |                                                                                                             |                |
| recentContactPositive | boolean | [true, false]                           |                                                             |                                                                                                             |                |
| vaccinationCard       | boolean | [true, false]                           |                                                             |                                                                                                             |                |
| passedCovid           | boolean | [true, false]                           |                                                             |                                                                                                             |                |
| capacityProblems      | boolean | [true, false]                           |                                                             |                                                                                                             |                |
| temperature           | int     | (-Inf, 0), [0,15), [15, 35), [35, Inf)  | -2147483648, 0, 15, 35, 2147483647                          | -2147483649, -2147483648, -2147483647, -1, 0, 1, 14, 15, 16, 34, 35, 36, 2147483646, 2147483647, 2147483648 | -99999999999   |
| humidity              | double  | (-Inf, 0.15), [0.15, 0.60), [0.60, Inf) |-1.7976931348623157E3080.15, 0.60, 1.7976931348623157E308|  -1.7976931348623158E308, -1.7976931348623157E308 -1.7976931348623156E308, 0.14, 0.15, 0.59, 0.60, 0.61, 1.7976931348623156E308, 1.7976931348623157E308, -1.7976931348623158E308                                                |                |
| precipitation         | boolean | [true, false]                           |                                                             |                                                                                                             |                |

## Calculate the maximum possible number of test cases that could be generated from the  test values.

If we consider the previous test values:
* isHealthy, symptoms, recentContactPositive, vaccinationCard, passedCovid, capacityProblems and precipitation are Boolean, so **7 variables take 2 values**, true or false.
* temperature: -2147483649, -2147483648, -2147483647, -1, 0, 1, 14, 15, 16, 34, 35, 36, 2147483646, 2147483647, 2147483648. So it can **take 15 values**.
* humidity: -1.7976931348623158E308, -1.7976931348623157E308 -1.7976931348623156E308, 0.14, 0.15, 0.59, 0.60, 0.61, 1.7976931348623156E308, 1.7976931348623157E308, -1.7976931348623158E308. So it can **take 11 values**.

As a result, the maximum number of combinations are 7*2*15*11 = 2310 test cases.

## Define some test suites using each use

## Define test suits to achieve pairwaise coverageby using the proposed algorithm in Lectures. You can check the results by means of the software PICT

## For code snippets that include decisions, propose a set of test cases to achieve coverage  of decisions.

## For code snippets that include decisions, propose test case sets to achieve MC/DC  coverage.

## Comment on the results of the number of test cases obtained in section 4, 5, and 6, as well as the execution of the oracles: what could be said about the coverage achieved?
