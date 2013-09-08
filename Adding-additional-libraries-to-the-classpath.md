You can add any additional Java libraries to the classpath by using the standard Maven functionality to add dependecies to the plugin.  For example you could add the JMeter Plugins library by doing the following:

    <plugin>
        <groupId>com.lazerycode.jmeter</groupId>
        <artifactId>jmeter-maven-plugin</artifactId>
        <version>1.8.1</version>
        <executions>
            <execution>
                <id>jmeter-tests</id>
                <phase>verify</phase>
                <goals>
                    <goal>jmeter</goal>
                </goals>
            </execution>
        </executions>
        <dependencies>
            <dependency>
                <groupId>kg.apc</groupId>
                <artifactId>jmeter-plugins</artifactId>
                <version>1.0.0</version>
            </dependency>
        </dependencies>
    </plugin>