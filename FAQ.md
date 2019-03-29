# Is there a bug in the plugin, I have added configuration but it's not being picked up?

In version 2.x of the jmeter-maven-plugin we are now using the maven phases and goals correctly.  This means that all configuration happens inside the configuration phase, and running the tests happens in the verify phase.  One of the side effects of this is that you can now no longer apply configuration overrides to the jmeter goal, because it is bound to the verify phase.  You will instead need to apply configuration to either the configure goal, or outside the execution block.

**This is now wrong:**
***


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
+---+
```

**It will need to be changed to either:**
***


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
                            <id>jmeter-configuration</id>
                            <goals>
                                <goal>configure</goal>
                            </goals>
                            <configuration>
                                <propertiesJMeter>
                                    <log_level.jmeter>DEBUG</log_level.jmeter>
                                </propertiesJMeter>
                            </configuration>
                        </execution>
                        <execution>
                            <id>jmeter-tests</id>
                            <goals>
                                <goal>jmeter</goal>
                            </goals>
                        </execution>     
                    </executions>                    
                </plugin>
            </plugins>
        </build>
    [...]
</project>
+---+
```

or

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
                        <propertiesJMeter>
                            <log_level.jmeter>DEBUG</log_level.jmeter>
                        </propertiesJMeter>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
+---+
```

# I have set the results format to XML, but they are still being generated as CSV?

Have you enabled report generation?  This will override the results format settings.  See [Generating Reports](Generating-Reports) for more information.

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