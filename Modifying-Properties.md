## Modifying Properties

* [Adding Additional Properties To &lt;propertiesJMeter&gt;](#1)
* [Adding Additional Properties To &lt;propertiesSaveService&gt;](#2)
* [Adding Additional Properties To &lt;propertiesUpgrade&gt;](#3)
* [Adding Additional Properties To &lt;propertiesUser&gt;](#4)
* [Adding Additional Properties To &lt;propertiesGlobal&gt;](#5)
* [Adding Additional Properties To &lt;propertiesSystem&gt;](#6)
* [&lt;propertiesReplacedByCustomFiles&gt;](#7)
* [Specifying A &lt;customPropertiesFile&gt;](#8)

***

<a id="1">
##Adding Additional Properties To &lt;propertiesJMeter&gt;

It is possible to set properties that configure the main JMeter library.  To set those properties you will need to specify each property in your **pom.xml** in the config element **&lt;propertiesJmeter&gt;** (The example below shows a property called **log_level.jmeter** being set).
Each property specified is merged into the JMeter properties file *jmeter.properties*, it will overwrite any identical properties within the file.

	+---+
	<project>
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
							<propertiesJmeter>
								<log_level.jmeter>DEBUG</log_level.jmeter>
							</propertiesJmeter>
						</configuration>
					</plugin>
				</plugins>
			</pluginManagement>
		</build>
		[...]
	</project>
	+---+

<a id="5">
##Adding Additional Properties To &lt;propertiesGlobal&gt;

Global properties are properties that are sent to the remote machines.
To set those properties you will need to specify each property in your **pom.xml** in the config element **&lt;propertiesGlobal**&gt; (The example below shows a property called **threads** and a property called **testIterations** being set).
The properties are merged into the JMeter properties file **global.properties** and overwrite identical properties within the file.

	+---+
	<project>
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
							<propertiesGlobal>
								<threads>10</threads>
								<testIterations>5</testIterations>
							</propertiesGlobal>
						</configuration>
					</plugin>
				</plugins>
			</pluginManagement>
		</build>
		[...]
	</project>
	+---+