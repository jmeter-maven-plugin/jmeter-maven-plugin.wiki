JMeter now supports the ability to [generate reports](https://jmeter.apache.org/usermanual/generating-dashboard.html), as a result you can do the same with this plugin.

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
                        <generateReports>true</generateReports>                       
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

**Note:** JMeter only supports report generation if your results file format is CSV.  As a result enabling `<generateReports>true</generateReports>` will result in your results file format automatically being changed to CSV format **_even if you have explicitly set it to XML format!_**
