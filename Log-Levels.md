#Log Levels

* [How To &lt;overrideRootLogLevel&gt;](#1)
* [Advanced Log Configuration](#2)
* [Individual Log Levels](#3)

***

<a id="1" />
##How To &lt;overrideRootLogLevel&gt;

You can specify a root log level for debug purposes.

```xml
+---+
<project>
    [...]
        <build>
            <plugins>
                <plugin>
                    <groupId>com.lazerycode.jmeter</groupId>
                    <artifactId>jmeter-maven-plugin</artifactId>
                    <version>1.10.1</version>
                    <executions>
                        <execution>
                            <id>jmeter-tests</id>
                            <phase>verify</phase>
                            <goals>
                                <goal>jmeter</goal>
                            </goals>
                            <configuration>
                                <overrideRootLogLevel>debug</overrideRootLogLevel>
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

Setting the root log level will always override any settings for individual category log levels (as a result if the **&lt;overrideRootLogLevel&gt;** is set all category log levels set elsewhere will be ignored.

<a id="2" />
##Advanced Log Configuration

If you add a "logkit.xml" into the `<testFilesDirectory>` it will now be copied into the /bin folder.  If one does not exist the default one supplied with JMeter will be used instead.  If you don't want to call your advanced log config file "logkit.xml", you can specify the filename using:

```xml
+---+
<project>
    [...]
        <build>
            <plugins>
                <plugin>
                    <groupId>com.lazerycode.jmeter</groupId>
                    <artifactId>jmeter-maven-plugin</artifactId>
                    <version>1.10.1</version>
                    <executions>
                        <execution>
                            <id>jmeter-tests</id>
                            <phase>verify</phase>
                            <goals>
                                <goal>jmeter</goal>
                            </goals>
                            <configuration>
                                <logConfigFilename>myFile.xml</logConfigFilename>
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

<a id="3" />
##Individual Log Levels

You can override individual log levels by setting them in your jmeter.properties file.  If you want to override them in the POM have a look at Adding [Additional Properties To **&lt;propertiesJMeter&gt;**](Modifying-Properties#wiki-1).