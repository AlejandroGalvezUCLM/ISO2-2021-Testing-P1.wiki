Welcome to the ISO2-2021-Testing-P1 wiki!

# Description of the problem

The aim is to develop an application that generates a recommendation on leisure activities 
depending on the weather conditions, the state of health of the users and the characteristics of 
the spaces where leisure activities can be enjoyed. For this purpose, the following aspects will 
be considered:
* If the person is healthy and without any symptoms, with not recent contact in the last 
two weeks with anyone infected, has passed the COVID and has vaccination card (COVID 
passport in order) can perform any of the proposed activities. Otherwise, he/she will 
not be able to carry out any activity.
* If the weather temperature is below 0 degrees, the relative humidity is less than 15%, 
and there is precipitation of snow or water, then it is best to stay at home.
* If the weather temperature is below 0 degrees, the relative humidity is less than 15%, 
and there is no precipitation of snow or water, you can go skiing, if the allowed capacity 
by the relevant legislation is not exceeded.
If the weather temperature is between 0 and 15 degrees, and there is no precipitation 
of water (rain), then it is possible to go hiking, if the allowed capacity of the planned 
space is not exceeded.
* If the weather temperature is between 15 and 25 degrees, it is not raining, and it is not 
cloudy and there is no relative humidity above 60%, then it is possible to go sightseeing 
in the open air if the city has no restrictions on confinement.
* If the weather temperature is between 25 and 35 degrees, and it is not raining, the 
recommendation is to go out for a beer if the establishment does not have allowed
capacity problems.
* If the weather temperature is above 30 degrees and it is not raining, the 
recommendation is to go to the beach or to the swimming pool. The swimming pool 
cannot exceed the allowed capacity.

# What is requested

1. Write, at least the pseudocode of the identified method.
2. Identify the variables that must be considered to test the method. 
3. Identify the test values for each one of the variables previously identified, specifying the 
technique used to obtain each of those values).
4. Calculate the maximum possible number of test cases that could be generated from the 
test values.
5. Define some test suites using each use
6. Define test suits to achieve pairwaise coverageby using the proposed algorithm in 
Lectures. You can check the results by means of the software PICT1
7. For code snippets that include decisions, propose a set of test cases to achieve coverage 
of decisions.
8. For code snippets that include decisions, propose test case sets to achieve MC/DC 
coverage.
9. Comment on the results of the number of test cases obtained in section 4, 5, and 6, as 
well as the execution of the oracles: what could be said about the coverage achieved?




