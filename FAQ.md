# Is there a bug in the plugin, I have added configuration but it's not being picked up?

In version 2.x of the jmeter-maven-plugin we are now using the maven phases and goals correctly.  This means that all configuration happens inside the configuration phase, and running the tests happens in the verify phase.  One of the side effects of this is that you can now no longer apply configuration overrides to the jmeter goal, because it is bound to the verify phase.  You will instead need to apply configuration to either the configure goal, or outside the execution block.

**This is now wrong:**
***


```xml
<project>
    [...]
        <build>
            <plugins>
                <plugin>
                    <groupId>com.lazerycode.jmeter</groupId>
                    <artifactId>jmeter-maven-plugin</artifactId>
                    <version>3.3.0</version>
                    <executions>
                        <execution>
                            <id>jmeter-tests</id>
                            <goals>
                                <goal>jmeter</goal>
                            </goals>
                            <configuration>
                                <propertiesJMeter>
                                    <log_level.jmeter>DEBUG</log_level.jmeter>
                                </propertiesJMeter>
                            </configuration>
                        </execution>
                    </executions>                    
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

**It will need to be changed to either:**
***


```xml
<project>
    [...]
        <build>
            <plugins>
                <plugin>
                    <groupId>com.lazerycode.jmeter</groupId>
                    <artifactId>jmeter-maven-plugin</artifactId>
                    <version>3.3.0</version>
                    <executions>
                        <!-- Generate JMeter configuration -->
                        <execution>
                            <id>configuration</id>
                            <goals>
                                <goal>configure</goal>
                            </goals>
                            <configuration>
                                <propertiesJMeter>
                                    <log_level.jmeter>DEBUG</log_level.jmeter>
                                </propertiesJMeter>
                            </configuration>
                        </execution>
                        <!-- Run JMeter tests -->
                        <execution>
                            <id>jmeter-tests</id>
                            <goals>
                                <goal>jmeter</goal>
                            </goals>
                        </execution>
                        <!-- Fail build on errors in test -->
                        <execution>
                            <id>jmeter-check-results</id>
                            <goals>
                                <goal>results</goal>
                            </goals>
                        </execution>
                    </executions>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

or

```xml
<project>
    [...]
        <build>
            <plugins>
                <plugin>
                    <groupId>com.lazerycode.jmeter</groupId>
                    <artifactId>jmeter-maven-plugin</artifactId>
                    <version>3.3.0</version>
                    <executions>
                        <!-- Generate JMeter configuration -->
                        <execution>
                            <id>configuration</id>
                            <goals>
                                <goal>configure</goal>
                            </goals>
                        </execution>
                        <!-- Run JMeter tests -->
                        <execution>
                            <id>jmeter-tests</id>
                            <goals>
                                <goal>jmeter</goal>
                            </goals>
                        </execution>
                        <!-- Fail build on errors in test -->
                        <execution>
                            <id>jmeter-check-results</id>
                            <goals>
                                <goal>results</goal>
                            </goals>
                        </execution>
                    </executions> 
                    <configuration>
                        <propertiesJMeter>
                            <log_level.jmeter>DEBUG</log_level.jmeter>
                        </propertiesJMeter>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

# I have set the results format to XML, but they are still being generated as CSV?

Have you enabled report generation?  This will override the results format settings.  See [Generating Reports](Generating-Reports.md) for more information.

# How do I filter results after execution?  

For the purposes of this FAQ entry we are going to assume that you want to run something like `jmeter/bin/FilterResults.sh --input-file` after the JMeter run has completed.  You can use the maven exec plugin (https://www.mojohaus.org/exec-maven-plugin/) to do this.

An example plugin configuration to do this is as follows:

```
<plugin>
    <artifactId>exec-maven-plugin</artifactId>
    <version>1.6.0</version>
    <groupId>org.codehaus.mojo</groupId>
    <executions>
        <execution>
            <id>Filter Results</id>
            <phase>post-integration-test</phase>
            <goals>
                <goal>exec</goal>
            </goals>
            <configuration>
                <executable>bash</executable>
                <commandlineArgs>${project.build.directory}/jmeter/bin/FilterResults.sh --input-file</commandlineArgs>
            </configuration>
        </execution>
    </executions>
</plugin>
```

# I'm seeing errors after upgrading to the latest version of the plugin/Modifying the JMeter version!

Whenever it is run, the JMeter Maven Plugin will download a clean install of JMeter and build up a JMeter directory structure that it will copy files into in your target directory.  If you have done anything that could change the JMeter version that is being downloaded you will need to perform a `mvn clean` to delete all of the old files from the JMeter directory in your target directory.  If you do not do this you may end up with a mix of dependencies from different JMeter versions which could cause errors like this:

```
[INFO] Starting process with:[java, -Xms512M, -Xmx512M, -jar, ApacheJMeter-4.0.jar, -d, /jmeter-testproject/target/jmeter, -e, -j, /jmeter-testproject/target/jmeter/logs/PythonServer Perf Testing.jmx.log, -l, /jmeter-testproject/target/jmeter/results/20180516-PythonServer Perf Testing.csv, -n, -o, /jmeter-testproject/target/jmeter/reports/PythonServer Perf Testing_20180516_115645, -t, jmeter/testFiles/PythonServer Perf Testing.jmx]
[INFO] java.lang.InstantiationError: org.apache.log.Logger
[INFO] 	at org.apache.log.Hierarchy.<init>(Hierarchy.java:73)
[INFO] 	at org.apache.log.Hierarchy.<clinit>(Hierarchy.java:39)
[INFO] 	at org.apache.jorphan.logging.LoggingManager.getLoggerForClass(LoggingManager.java:243)
[INFO] 	at org.apache.jmeter.JMeter.<clinit>(JMeter.java:106)
[INFO] 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
[INFO] 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
[INFO] 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
[INFO] 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
[INFO] 	at java.lang.Class.newInstance(Class.java:442)
[INFO] 	at org.apache.jmeter.NewDriver.main(NewDriver.java:243)
```
 
The fix is make sure that after upgrading the JMeter Maven Plugin to a new version, or changing your JMeter configuration in the plugin configuration block, you should do the following:

```
mvn clean verify
```

# How to I execute a specific configuration from the command line?

If you want to execute a specific configuration you can specify it with the following command:

```
mvn jmeter:configure@configuration jmeter:gui@configuration
```
