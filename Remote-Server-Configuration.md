# Distributed testing pre-requisite

Since JMeter 4.0, you need to create a keystore that will be used by JMeter to secure RMI communication between client and server.

See [Setting up SSL](https://jmeter.apache.org/usermanual/remote-test.html#setup_ssl) in JMeter documentation.

It mainly consists of calling jmeter/bin/create-rmi-keystore.(sh/bat) and putting the generated file **rmi_keystore.jks** in:

* src/test/conf/rmi_keystore.jks

# Remote Start And Stop Of Servers Via &lt;remoteConfig&gt;

Setting the **&lt;startServersBeforeTests&gt;** option will result in a --runremote command being send to JMeter which will start up any remote servers you have defined in your _jmeter.properties_ when your first test starts.

Setting the **&lt;stopServersAfterTests&gt;** option will result in a --remoteexit command being send to JMeter which will shut down all remote servers defined in _jmeter.properties_ after your last test has been run.

**&lt;startServersBeforeTests&gt;** and **&lt;stopServersAfterTests&gt;** can be used independantly so that it is possible to use another process to start and stop servers if required.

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
                        <remoteConfig>
                            <startServersBeforeTests>true</startServersBeforeTests>
                            <stopServersAfterTests>true</stopServersAfterTests>
                        </remoteConfig>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

You can configure the plugin to perform a remote start and stop for each individual test by setting the **&lt;startAndStopServersForEachTest&gt;** variable to true.  If you set this along with **&lt;startServersBeforeTests&gt;** and **&lt;stopServersAfterTests&gt;** the **&lt;startServersBeforeTests&gt;** and **&lt;stopServersAfterTests&gt;** settings will be ignored.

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
                        <remoteConfig>
                            <startAndStopServersForEachTest>false</startAndStopServersForEachTest>
                        </remoteConfig>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```

Instead of starting all remote servers, you can specify which ones to start by using the **&lt;serverList&gt;** option, this will accept a comma separated list of servers for JMeter to start (these must be defined in your _jmeter.properties_, see the [remote testing page](http://jmeter.apache.org/usermanual/remote-test.html) in the JMeter manual).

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
                        <remoteConfig>
                            <startServersBeforeTests>true</startServersBeforeTests>
                            <serverList>server1,server2</serverList>
                            <stopServersAfterTests>true</stopServersAfterTests>
                        </remoteConfig>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    [...]
</project>
```
