##### Example 3: Mean and Standard Deviation
```java
public class MeanStdDev {
	private static final Random RND = new Random();
	private static final int N = 10000;
	private static final double EXP_MEAN = 0;//expected mean
	public static void main(String[] args) {
		MutableDecimal10f mean = new MutableDecimal10f();
		MutableDecimal10f var = new MutableDecimal10f();
		for (int i = 0; i < N; i++) {
			double value = RND.nextGaussian();
			mean.add(value);
			var.addSquared(Decimal10f.valueOf(value).subtract(EXP_MEAN));
		}
		System.out.println("Mean: " + mean.divide(N));
		System.out.println("Variance: " + var.divide(N));
		System.out.println("StdDev: " + var.sqrt());
	}
}

```