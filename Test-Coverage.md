### Test Coverage Overview

![decimal4j test coverage overview](http://decimal4j.org/img/d4j-test-coverage.png)

### Testing Strategy

We know that test coverage does not guarantee bug free code. But we do believe that untested code is almost a guarantee for bugs! 

Hence we have tried hard to achieve a high test coverage for the decimal4j library. We are testing all arithmetic operations, all scales, all rounding modes etc. However this does not come for free: a full coverage build takes almost 7 hours on our build server! 

This is why we have introduced different test variants for decimal4j builds. For more information on test variants see next section.

### Testing Variants
| Variant  | Build Duration | Tested Scales | Rounding Modes      | Rounding Modes + Overflow Check | Random Tests |
| :------: | -------------: | ------------: | ------------------: | ------------------------------: | -----------: | 
| TINY     | ???            | 0,9,18        | DOWN, HALF_UP       | DOWN, UNNECESSARY               | ~100         |
| SMALL    | ???            | 0,6,9,18      | DOWN, HALF_UP       | DOWN, HALF_UP, UNNECESSARY      | ~1000        |
| STANDARD | ~5min          | 0,6,9,18      | DOWN, HALF_UP, HALF_EVEN | DOWN, HALF_UP, UNNECESSARY | ~1000        |
| LARGE    | ???            | 0,6,9,17,18   |                     |                                 | ~10000       |
| ALL      | !!! ~7h        | 0-18          | (ALL)               | (ALL)                           | ~10000       |

| Feature / Variant | TINY          | SMALL         | STANDARD                     | LARGE           | ALL      |
| ----------------- | ------------: | ------------: | ---------------------------: | --------------: | -------: |
| Build Duration    | <2min         | <4min         | <6min                        |  ???            |      ~7h |
| Tested Scales     | 0,9,18        | 0,**6**,9,18  | 0,6,9,18                     | 0,6,9,**17**,18 | **0-18** |
| Rounding Modes    | DOWN, HALF_UP | DOWN, HALF_UP | DOWN, HALF_UP, **HALF_EVEN** | **UP**, DOWN, HALF_UP, HALF_EVEN, **UNNECESSARY** | **(all)** |
| Rounding Modes + Overflow Check    | DOWN, UNNEC- ESSARY | DOWN, **HALF_UP**, UNNEC- ESSARY | DOWN, HALF_UP, UNNEC- ESSARY | **UP**, DOWN, HALF_UP, **HALF_EVEN**, UNNECESSARY | **(all)** |


* **TINY:** small number of random tests (usually 100 per test)
* **SMALL:** medium number of random tests (usually 1000 per test)
* **STANDARD:** (default) standard test cases, medium number of random tests (usually 1000 per test)
* **LARGE:** all test cases, all scales, all rounding modes, large number of random tests (usually 10000 per test) 
* **ALL:** all test cases, all scales, all rounding modes, large number of random tests (usually 10000 per test)

Test variants are controlled via system properties when running the build, e.g.
```
gradle clean jacoco test -DtestVariant=SMALL
```