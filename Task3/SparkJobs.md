# Creating JAR files that can run with spark
In order to have the jave files be compiled from the proper Java runtime version and to avoid other problems, it's easier to use maven to generate the project.

## Installation
To install maven run:

`sudo apt install maven`

## Creating a project
To create a project directory run:

`mvn archetype:generate -DgroupId=org -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4 -DinteractiveMode=false`

| option | meaning |
| ------ | ------ |
| -DgroupId    | sets the folder structure after `src/main/java`. Folder structure will be `src/main/java/[DgroupId]/App.java` |
| -DartifactId | sets the name of the containing folder which has `src` and `pom.xml` |

---

After the project has been created we have to edit the `pom.xml` file.
After `<version>1.0-SNAPSHOT</version>` add the following:
```xml
<build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>8</source>
                    <target>8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
```
Next in the dependencies tag add all desired imports like hadoop, spark etc.
```xml
<dependencies>
        <dependency>
            <groupId>org.apache.spark</groupId>
            <artifactId>spark-core_2.12</artifactId>
            <version>3.3.1</version>
        </dependency>
        ...
        <dependency>...</dependency>
    </dependencies>
```

---
Finally you can write your java code and when the program is ready to be compiled run:`mvn package` or `mvn install`.

To run a spark-submit job:
`spark-submit --class {-DgroupId}.{-DartifactId}.App target/{*}.jar`

Where:
* `{-DgroupId}` is the provided `-DgroupId` option when making the maven project.
* `{-DartifactId}` is the provided `-DartifactId` option when making the maven project.
* `*.jar` is the name of the jar file within `target/`. It should containg just one jar file with the name you chose for the application

# Guides
### [Creating maven project](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
