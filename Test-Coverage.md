### Test Coverage Overview

![decimal4j test coverage overview](http://decimal4j.org/img/d4j-test-coverage.png)

### Testing Strategy

We know that test coverage does not guarantee bug free code. But we do believe that lack of coverage is almost a guarantee for bugs! 

Hence we have tried hard to achieve a high test coverage for the decimal4j library. We are testing all arithmetic operations, all scales, all rounding modes etc. However this does not come for free: a full coverage build takes almost 7 hours on our build server! 

This is why we have introduced different test variants for decimal4j builds. For more information on test variants see next section.

### Testing Variants
Test variants are controlled via system properties when running the build, e.g.
```
gradle clean jacoco test -DtestVariant=SMALL
```

| Feature / Variant | TINY          | SMALL         | STANDARD                     | LARGE           | ALL       |
| ----------------- | ------------: | ------------: | ---------------------------: | --------------: | --------: |
| Build Duration    | <2min         | <4min         | <6min                        | ~10min          |      ~7h  |
| Tested Scales     | 0,9,18        | 0,**6**,9,18  | 0,6,9,18                     | 0,6,9,**17**,18 | **0-18**  |
| Rounding Modes    | DOWN, HALF_UP | DOWN, HALF_UP | DOWN, HALF_UP, **HALF_EVEN** | **UP**, DOWN, HALF_UP, HALF_EVEN, **UNNEC.** | **(all)** |
| Rounding Modes + Overflow Check    | DOWN, UNNEC. | DOWN, **HALF_UP**, UNNEC. | DOWN, HALF_UP, UNNEC. | **UP**, DOWN, HALF_UP, **HALF_EVEN**, UNNEC. | **(all)** |
| Random Tests*     | 100          | **1000**       | 1000                         | **10000**       | 10000     |
| Special Values**  | 61           | **141**        | **159**                      | **171**         | **231**   |

\* Random test count per unit test

\** Note that the number of special cases has a big impact on the build performance because the number is squared for operations with two arguments!

Test scales can be controlled separately, to run STANDARD test with ALL scales:
```
gradle clean jacoco test -DtestScales=ALL
```

Test cases can also be chosen separately, which impacts the special cases and # of random tests:
```
gradle clean jacoco test -DtestCases=ALL
```

Rounding modes and overflow modes are determined by the test variant only.