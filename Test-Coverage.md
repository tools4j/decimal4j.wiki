### Test Coverage Overview

![decimal4j test coverage overview](http://decimal4j.org/img/d4j-test-coverage.png)

### Testing Strategy

We know that test coverage does not guarantee bug free code. But we do believe that untested code is almost a guarantee for bugs! 

Hence we have tried hard to achieve a high test coverage for the decimal4j library. We are testing all arithmetic operations, all scales, all rounding modes etc. However this does not come for free: a full coverage build takes almost 7 hours on our build server! 

This is why we have introduced different test variants for decimal4j builds:
* **TINY: **
* **SMALL: **
* **STANDARD: ** standard test cases
* **ALL:** all test cases, all scales, all rounding modes, largest number of random tests

Test variants are controlled via system properties when running the build, e.g.
`gradle clean jacoco test -DtestVariant=SMALL`

### Running the Coverage Build