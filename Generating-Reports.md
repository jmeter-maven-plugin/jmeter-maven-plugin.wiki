JMeter now supports the ability to [generate reports](https://jmeter.apache.org/usermanual/generating-dashboard.html), as a result you can do the same with this plugin.

```xml
<project>
    [...]
        <build>
            <plugins>
                <plugin>
                    <groupId>com.lazerycode.jmeter</groupId>
                    <artifactId>jmeter-maven-plugin</artifactId>
                    <version>3.6.0</version>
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

By default the result directory is set to "${project.build.directory}/jmeter/reports" but you can change the report directory with add to configuration <code>&lt;reportDirectory&gt;${project.build.directory}/report-new-directory&lt;/reportDirectory&gt;</code>.

You could use the maven variable <code>${maven.build.timestamp}</code> to add the timestamp in the report directory name.
1. Change the timestamp format without character':' likes &lt;properties&gt;&lt;maven.build.timestamp.format&gt;yyyy-MM-dd'T'HH'h'mm'm'ss's'&lt;/maven.build.timestamp.format&gt;&lt;/properties&gt;
	</properties>
2. In the configuration, set the reportDirectory likes : &lt;reportDirectory&gt;${project.build.directory}/report-${maven.build.timestamp}&lt;/reportDirectory&gt; , e.g directory name : target/report-2024-11-07T11h19m21s
