# Test Results

* [Choosing The &lt;resultsFileFormat&gt;](#4)
* [Disabling The &lt;testResultsTimestamp&gt;](#1)
* [Enabling &lt;appendResultsTimestamp&gt;](#2)
* [Setting The &lt;resultsFileNameDateFormat&gt;](#3)
* [Specifying the &lt;resultsDirectory&gt;](#5)
* [Setting &lt;ignoreResultFailures&gt;](#6)
* [Setting &lt;suppressJMeterOutput&gt;](#7)
* [Setting &lt;skipTests&gt;](#8)
* [Setting &lt;errorRateThresholdInPercent&gt;](#9)

***

<a id="4" />

## Choosing The &lt;resultsFileFormat&gt;

JMeter is capable of creating .jtl (an XML format) test results and csv test results.  By default this plugin uses the .csv format since version 2.6.0.  You can switch this to xml format if you prefer.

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
                        <resultsFileFormat>csv</resultsFileFormat>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

If you have enabled reports using the `<generateReports>true</generateReports>` configuration setting, this setting will be overridden!  See [Generating Reports](Generating-Reports.md) for more information.

<a id="1" />

## Disabling The &lt;testResultsTimestamp&gt;

By default this plugin will add a timestamp to each results file that it generates.  If you do not want a timestamp added you can disable this behaviour by setting the **&lt;testResultsTimestamp&gt;** configuration setting to false.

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
                        <testResultsTimestamp>false</testResultsTimestamp>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

<a id="2" />

## Enabling &lt;appendResultsTimestamp&gt;

When **&lt;testResultsTimestamp&gt;** is set to true the default positioning of the timestamp is at the start of the results filename.  You can set the **&lt;appendResultsTimestamp&gt;** to true to make the plugin add the timestamp to the end of the results filename.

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
                        <appendResultsTimestamp>true</appendResultsTimestamp>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

<a id="3" />

## Setting The &lt;resultsFileNameDateFormat&gt;

The default format for the timestamp added to results filenames created by the plugin is a basic ISO_8601 date format (YYYMMDD).  You can modify the format of the timestamp by setting the **&lt;resultsFileNameDateFormat&gt;** configuration setting, we use a JodaTime DateTimeFormatter (See [http://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormat.html](http://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormat.html))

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
                        <resultsFileNameDateFormat>MMMM, yyyy</resultsFileNameDateFormat>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

<a id="5" />

## Specify the &lt;resultsDirectory&gt;

By default all JMeter test result will be written to **${project.base.directory}/target/jmeter/results**.  You can modify this by setting the **`<resultsDirectory>`** to an explicit file location.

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
                        <resultsDirectory>/tmp/jmeter</resultsDirectory>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

<a id="6" />

## Setting &lt;ignoreResultFailures&gt;

By default the this plugin will stop maven execution if any failures are found within the .jtl or .csv results file.  If you don't want the maven execution to stop you can tell the plugin to ignore failures using the **&lt;ignoreResultFailures&gt;** configuration setting.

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
                    </executions>
                    <configuration>
                        <ignoreResultFailures>true</ignoreResultFailures>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

<a id="7" />

## Setting &lt;suppressJMeterOutput&gt;

By default all JMeter output is printed to the console.  If you do not want to see all of the output generated by JMeter you can turn it off by setting the **&lt;suppressJMeterOutput&gt;** configurations setting to true.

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
                        <suppressJMeterOutput>true</suppressJMeterOutput>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

<a id="8" />

## Setting &lt;skipTests&gt;

You can now use the **&lt;skipTests&gt;** configurations setting to make maven skip the performance tests.  Suggested configuration is as follows:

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
                        <skipTests>${skipTests}</skipTests>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

This will allow you to run:

	mvn verify –DskipTests=true

And the performance test step will be skipped

<a id="9" />

## Setting &lt;errorRateThresholdInPercent&gt; (Since 2.8.1)

By default this plugin will stop maven execution if any failures are found within the .jtl or .csv results file.  If you want the maven execution to consider build as failed only if the error rate is higher than expected value, then set **&lt;errorRateThresholdInPercent&gt;** configuration setting.
Below configuration will fail build only if error rate is higher than 1%.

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
                        <errorRateThresholdInPercent>1</errorRateThresholdInPercent>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```
