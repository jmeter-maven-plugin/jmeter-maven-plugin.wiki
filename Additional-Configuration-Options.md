#Additional Configuration Options

* [Setting &lt;ignoreResultFailures&gt;](#1)
* [Setting &lt;suppressJMeterOutput&gt;](#2)
* [Setting &lt;skipTests&gt;](#3)

***

<a id="1">
##Setting &lt;ignoreResultFailures&gt;

<a id="2">
##Setting &lt;suppressJMeterOutput&gt;

<a id="3">
##Setting &lt;skipTests&gt;

You can now use the **&lt;skipTests&gt** configurations setting to make maven skip the performance tests.  Suggested configuration is as follows:

    +---+
	<project>
        <properties>
            <skipTests>false</skipTests>
        </properties>
		[...]
		<build>
			<pluginManagement>
				<plugins>
					<plugin>
						<groupId>${project.groupId}</groupId>
						<artifactId>${project.artifactId}</artifactId>
						<version>${project.version}</version>
						<executions>
							<execution>
								<id>jmeter-tests</id>
								<phase>verify</phase>
								<goals>
									<goal>jmeter</goal>
								</goals>
							</execution>
						</executions>
						<configuration>
                            <skipTests>${skipTests}</skipTests>
						</configuration>
					</plugin>
				</plugins>
			</pluginManagement>
		</build>
		[...]
	</project>
	+---+

This will allow you to run:

	mvn verify –DskipTests=true

And the performance test step will be skipped