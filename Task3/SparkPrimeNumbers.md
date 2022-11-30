# Example code for calculating primes
The bellow example for calculating primes was found from this [article](https://www.jofre.de/?p=1466)
```java
import org.apache.spark.api.java.function.MapFunction;
import org.apache.spark.sql.Dataset;
import org.apache.spark.sql.Encoders;
import org.apache.spark.sql.SparkSession;
import scala.Tuple2;
 
public class Main {
 
  private static boolean isPrime(long n) {
    for (long i = 2; 2 * i < n; i++) {
      if (n % i == 0) {
        return false;
      }
    }
    return true;
  }
 
  public static void main(String[] args) {
    SparkSession spark = SparkSession.builder().appName("PrimeApp").getOrCreate();
    Dataset<Tuple2<Long, Boolean>> rnd = spark.range(0L, 1000000L).map(
      (MapFunction<Long, Tuple2<Long, Boolean>>) x -> new Tuple2<Long, Boolean>(x, isPrime(x)), Encoders.tuple(Encoders.LONG(), Encoders.BOOLEAN()));
    rnd.show(false);
    spark.stop();
  }
 
}
```
The above code checks if a number n is divisible by any number from 2 up to $`\frac{n}{2}`$. If it is not, then it's a prime number.


For this week's tasks we also save the 50th to 100th prime. For this we can use bash commands on the file containing the primes:
```bash
# sort numbers from a file
-cat 'filename' | sort -n

#  sort and get 50th to 100th number
-cat 'filename' | sort -n | sed -n '50,100p'
```
test again