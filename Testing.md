
## Write, at least the pseudocode of the identified method.
Code uploaded in the main branch. [Check it here](https://github.com/AlejandroGalvezUCLM/ISO2-2021-Testing-P1/tree/main/testing1/src/main/java/A03/testing1)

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
I realized that they always took the same values in our values, I decided to joined them in just one so testing will be easier.

* **Place**:
  * _boolean capacityProblems_: this variable used to be 2: restrictions and capacityExceeded, but I decided to join them in just one for the same reasons as precipitation.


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
| humidity              | double  | (-Inf, 0.15), [0.15, 0.60), [0.60, Inf) |-1.7976931348623157E3080.15, 0.60, 1.7976931348623157E308|  -1.7976931348623158E308, -1.7976931348623157E308 -1.7976931348623156E308, 0.14, 0.15, 0.16, 0.59, 0.60, 0.61, 1.7976931348623156E308, 1.7976931348623157E308, -1.7976931348623158E308                                                |     0.20           |
| precipitation         | boolean | [true, false]                           |                                                             |                                                                                                             |                |

## Calculate the maximum possible number of test cases that could be generated from the  test values.

If we consider the previous test values:
* isHealthy, symptoms, recentContactPositive, vaccinationCard, passedCovid, capacityProblems and precipitation are Boolean, so **7 variables take 2 values**, true or false.
* temperature: -2147483649, -2147483648, -2147483647, -1, 0, 1, 14, 15, 16, 34, 35, 36, 2147483646, 2147483647, 2147483648. So it can **take 15 values**.
* humidity: -1.7976931348623158E308, -1.7976931348623157E308 -1.7976931348623156E308, 0.14, 0.15, 0.16, 0.20, 0.59, 0.60, 0.61, 1.7976931348623156E308, 1.7976931348623157E308, -1.7976931348623158E308. So it can **take 13 values**.

As a result, the maximum number of combinations are 7*2*15*13 = 2730 test cases.

However, most of the boolean variables(those corresponding to the person), could be seen just as a precondition of our main method(which is to choose the activity) because they are ony used to chek if that person CAN do any activity or, by contrast, he/she must stay at home because it is not safe enough.
So, if we do not take these variables into account, the number of test cases decreases drastically: 2 * 2 * 15 * 13 = 780.

As an own decision, I will follow this model where we just test the main method, because i think that the one related to if the person is safe is an independent one so it should be tested isolated.

## Define some test suites using each use
Model is this way:
* Test suit X:
  * Weather(temperature, humidity, precipitation)
  * Place(capacityProblems)
As I mentioned before, we only check the method that choose the acivity, so I just suppose that the Person is safe to do any activity. This is, he is healthy, he does not have symptoms, he did not have recent contact with positive, he has a vaccination card and he has passed covid

In **Each use** every interesting value that I selected previously must be used at least in one test case but here I will simplify it in just 5 examples.

* Test suit 1:
  * Weather(-1, 0.14, true)
  * Place(true)

* Test suit 2:
  * Weather(-2147483647, 0.14, false)
  * Place(false)

* Test suit 3:
  * Weather(14, 0.15, false)
  * Place(false)

* Test suit 4:
  * Weather(16, 0.16, false)
  * Place(false)

* Test suit 5:
  * Weather(34, 0.61, false)
  * Place(false)

To reach each use coverage, we would need to test 15 test cases, so every value would be taken at least once.

[Each Use testing here](https://github.com/AlejandroGalvezUCLM/ISO2-2021-Testing-P1/blob/main/testing1/src/test/java/A03/testing1/RecommendationEachUseTest.java)

## Define test suits to achieve pairwaise coverage by using the proposed algorithm in Lectures. You can check the results by means of the software PICT

In this coverage test cases must visit, at least once, every pair of values of two any parameter. Due to the number of variables, I have made use of PICT1 and as a result 181 test cases would be needed.

The solution is in the file named [pairwaise.txt](https://github.com/AlejandroGalvezUCLM/ISO2-2021-Testing-P1/blob/main/pairwaise.txt).

You can check the test values used to generate it in the file named [test_values.txt](https://github.com/AlejandroGalvezUCLM/ISO2-2021-Testing-P1/blob/main/testing_values.txt).

[Pairwise testing here](https://github.com/AlejandroGalvezUCLM/ISO2-2021-Testing-P1/blob/main/testing1/src/test/java/A03/testing1/RecommendationPairwiseTest.java)

## For code snippets that include decisions, propose a set of test cases to achieve coverage  of decisions.

To achieve decisions coverage, each decision must be evaluated as true or false at least one.
As I have modulated the code so each decision of the method to test is subdivided in different methods, I will test each one of these methods to obtain a true and a false. So for example testCheckStayHome() is testing the method that contain the decision about staying or not at home.

[Decision testing file](https://github.com/AlejandroGalvezUCLM/ISO2-2021-Testing-P1/blob/main/testing1/src/test/java/A03/testing1/RecommendationDecisionTest.java)


## For code snippets that include decisions, propose test case sets to achieve MC/DC  coverage.
To achieve MC/DC coverage every possible value of a conditions must determine the output of the decision at least once. So, I have made some tables for each of the method that contains a decision to do it in the minimum number of test cases.
* CheckStayHome:

[![check-Stay-Home.png](https://i.postimg.cc/MpmxpNqF/check-Stay-Home.png)](https://postimg.cc/VJv277Sq)

* CheckGoSkiing:

[![check-Go-Skiing.png](https://i.postimg.cc/TwvLmBZv/check-Go-Skiing.png)](https://postimg.cc/hJMtRZD2)

* CheckGoHiking:

[![check-Go-Hiking.png](https://i.postimg.cc/X7XjN4v1/check-Go-Hiking.png)](https://postimg.cc/dLPP4MrG)

* CheckGoSightseeing:

[![Check-Go-Sightseeing.png](https://i.postimg.cc/MG05ckGg/Check-Go-Sightseeing.png)](https://postimg.cc/2q6hJKhx)

* CheckGoBeering:

[![Check-Go-Beering.png](https://i.postimg.cc/kDrRF41s/Check-Go-Beering.png)](https://postimg.cc/kRc57ndR)

* CheckGoSwimming:

[![Check-Go-Swimming.png](https://i.postimg.cc/P5j2drX1/Check-Go-Swimming.png)](https://postimg.cc/GHXkQRsp)

* CheckPersonIsSafe:
This is the one I mentioned that correspond to a precondition to our main method but I decided to included here even if it is way larger than the rest.

[![check-Is-Safe.png](https://i.postimg.cc/NfDV5HKQ/check-Is-Safe.png)](https://postimg.cc/2VqTt3dt)

[MC/DC testing here](https://github.com/AlejandroGalvezUCLM/ISO2-2021-Testing-P1/blob/main/testing1/src/test/java/A03/testing1/RecommendationMCDCTest.java)

## Comment on the results of the number of test cases obtained in section 4, 5, and 6, as well as the execution of the oracles: what could be said about the coverage achieved?

### Each Use Coverage:
This is the main method:

[![EU2.png](https://i.postimg.cc/xTvdrPTj/EU2.png)](https://postimg.cc/tYgbWWx8)

And here are its submethods:

[![EU1.png](https://i.postimg.cc/jqJ5cbp7/EU1.png)](https://postimg.cc/NLBBGWfs)

The percentage of coverage is as you can see:

[![EU3.png](https://i.postimg.cc/xTDdFZQF/EU3.png)](https://postimg.cc/z375y0Vn)


The percentage is not 100% because I have only made 5 tests instead of the 15 that woudl be needed to test every value.


### Pairwise Coverage:
This is the main method:

[![PW2.png](https://i.postimg.cc/mZdvPzX3/PW2.png)](https://postimg.cc/mhHXqDGh)

And here are its submethods:

[![PW1.png](https://i.postimg.cc/xC5Wyc02/PW1.png)](https://postimg.cc/cgK9d1g9)

The percentage of coverage is as you can see:

[![EU3.png](https://i.postimg.cc/xTDdFZQF/EU3.png)](https://postimg.cc/z375y0Vn)


The percentage is close to 100% because i have selected those values that can test most of the decisions, however, I have only made 9 tests when 181 were needed to test every pair of values.

### Decision Coverage:
This is the main method:

[![D2.png](https://i.postimg.cc/90pZfHt1/D2.png)](https://postimg.cc/4HYm8M0h)

And here are its submethods:

[![D1.png](https://i.postimg.cc/65MCJwQp/D1.png)](https://postimg.cc/xcbXMwHw)

The percentage of coverage is as you can see:

[![D3.png](https://i.postimg.cc/JhkXkk5s/D3.png)](https://postimg.cc/94cz3zS2)


The percentage is 100% as I have evauated every decision as true and false at least once, however, I have not tried that every possible value of a conditions determines the output of the decision at least once and that is why my code is not 100% green. This will be done in the MC/DC Coverage.

### MC/DC Coverage:
This is the main method:

[![MCDC2.png](https://i.postimg.cc/Z5TZ3tPp/MCDC2.png)](https://postimg.cc/hf3HWY5t)

And here are its submethods:

[![MCDC1.png](https://i.postimg.cc/rpZ8MnrW/MCDC1.png)](https://postimg.cc/XZFMggx7)

The percentage of coverage is as you can see:

[![MCDC3.png](https://i.postimg.cc/8PGVQQ09/MCDC3.png)](https://postimg.cc/QVfz1PsJ)


The percentage is 100% as I have evauated that every possible value of a conditions determines the output of the decision at least once.
