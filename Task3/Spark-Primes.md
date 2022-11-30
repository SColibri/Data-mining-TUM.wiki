# Example code for generating primes
This is the modified version of group1's code to directly write the prime numbers in `numbers.txt`:
```java
package org.MyPrimes.app;

import org.apache.spark.SparkConf;
import org.apache.spark.api.java.JavaRDD;
import org.apache.spark.api.java.JavaSparkContext;
import scala.Tuple2;

import java.io.FileWriter;
import java.io.IOException;

/**
 * Create file with primes
 *
 */
public class App
{
private static boolean isPrime(int n) {
//        int n_int = Integer.parseInt(n);
        int n_int = n;
        for (long i = 2; 2 * i <= n_int; i++) {
            if (n_int % i == 0) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) throws IOException {
        SparkConf sparkConf = new SparkConf().setAppName("Prime Number App");
        JavaSparkContext sparkContext = new JavaSparkContext(sparkConf);

        FileWriter myWriter = new FileWriter("numbers.txt");
        int NUM_SAMPLES = 1000000000;
        for (int i = 0; i <= NUM_SAMPLES; i++) {
            if (i % NUM_SAMPLES == 0){
                System.out.println("Almost there!");
            }
            if ( isPrime( i ) ){
                myWriter.write( String.valueOf(i) + '\n' );
            }
        }
        myWriter.close();

        JavaRDD<String> stringJavaRDD = sparkContext.textFile("file:///home/ubuntu/maven-projects/Spark-Primes/numbers.txt");
    }
}
```
Here the name of the application was chose as `My-Primes`.