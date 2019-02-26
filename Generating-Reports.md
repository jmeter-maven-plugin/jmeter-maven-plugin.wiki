JMeter now supports the ability to [generate reports](https://jmeter.apache.org/usermanual/generating-dashboard.html), as a result you can do the same with the this plugin.

```xml
+---+
<project>
    [...]
        <build>
            <plugins>
                <plugin>
                    <groupId>com.lazerycode.jmeter</groupId>
                    <artifactId>jmeter-maven-plugin</artifactId>
                    <version>USE LAST VERSION</version>
                    <executions>
                        <execution>
                            <id>jmeter-tests</id>
                            <goals>
                                <goal>jmeter</goal>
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
+---+
```

**Note:** JMeter only supports report generation if your results file format is CSV.  As a result enabling `<generateReports>true</generateReports>` will result in your results file format automatically being changed to CSV format **_even if you have explicitly set it to XML format!_**