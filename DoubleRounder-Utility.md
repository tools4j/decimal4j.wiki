#### Rounding Doubles with the DoubleRounder utility

The decimal4j library provides a rounding utility to round double values to an arbitrary number decimal points between 0 and 18. The rounding is efficient and garbage free.

See `DoubleRounder` [source](https://github.com/tools4j/decimal4j/blob/master/src/main/java/org/decimal4j/util/DoubleRounder.java) or [javadoc](http://decimal4j.org/javadoc/1.0.1/org/decimal4j/util/DoubleRounder.html).

***

###### Example: Rounding Doubles with the DoubleRounder utility 
```java
public class RoundDouble {
	public static void main(String[] args) {
		final double oneSeventh = 1.0 / 7.0;
		final double twoThirds = 2.0 / 3.0;
		
		System.out.println(oneSeventh);
		System.out.println(twoThirds);

		double rounded17 = DoubleRounder.round(oneSeventh, 3);
		double rounded23 = DoubleRounder.round(twoThirds, 3);
		System.out.println(rounded17);
		System.out.println(rounded23);

		System.out.println(DoubleRounder.round(oneSeventh, 3, RoundingMode.DOWN));
		System.out.println(DoubleRounder.round(twoThirds, 3, RoundingMode.DOWN));

		System.out.println(DoubleRounder.round(oneSeventh, 10));
		System.out.println(DoubleRounder.round(twoThirds, 10));

		System.out.println(DoubleRounder.round(oneSeventh, 15));
		System.out.println(DoubleRounder.round(twoThirds, 15));

		final double oneTenthPow18 = Math.pow(0.1, 18);
		System.out.println();
		System.out.println(oneTenthPow18);
		System.out.println(DoubleRounder.round(oneTenthPow18, 18));
	}
}
```
will output:
```
0.14285714285714285
0.6666666666666666
0.143
0.667
0.142
0.666
0.1428571429
0.6666666667
0.142857142857143
0.666666666666667

1.000000000000001E-18
1.0E-18
```