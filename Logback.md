[![Build Status](https://travis-ci.org/logentries/le_java.png?branch=master)](https://travis-ci.org/logentries/le_java)

LOGBACK
=======

To configure logback, you will need to perform the following:

    * (1) Install Logback (if you are not already using it).
    * (2) Install the Logentries Logback plugin.
    * (3) Configure the Logentries Logback plugin.

Maven Users
-----------

Place this in your pom.xml

    <dependencies>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>1.7.5</version>
        </dependency>
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.0.11</version>
        </dependency>
        <dependency>
            <groupId>com.logentries</groupId>
            <artifactId>logentries-appender</artifactId>
            <version>RELEASE</version>
        </dependency>
    </dependencies>

Configure the logback plugin
----------------------------

Download the required logback.xml config file from <a href="https://github.com/logentries/le_java/raw/master/configFiles/logback.xml.example">here</a>

Add this file to your project as it is the config which adds the plugin for logback to send logs to Logentries. This file should be in added to the classpath.

In this file, you will see the following:

    <?xml version="1.0" encoding="UTF-8" ?>
    <configuration>

        <appender name="LE"
            class="com.logentries.logback.LogentriesAppender">
            <Token>LOGENTRIES_TOKEN</Token>
            <Ssl>False</Ssl>
            <facility>USER</facility>
            <layout>
                <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </layout>
        </appender>

        <root level="debug">
            <appender-ref ref="LE" />
        </root>
    </configuration>

Replace the value "LOGENTRIES_TOKEN" with the token UUID that is to the right of your newly created logfile.

Note that internal debug support for the appender itself is only available with log4j.

Logging to DataHub
----------------

To log to a DataHub we can change logback.xml configuration to send logs to your instance of DataHub as seeb below.

    <?xml version="1.0" encoding="UTF-8" ?>
    <configuration>

        <appender name="LE"
            class="com.logentries.logback.LogentriesAppender">
            <Token>LOGENTRIES_TOKEN</Token>
            <Ssl>False</Ssl>
            <IsUsingDataHub>True</IsUsingDataHub>
            <DataHubAddr>localhost</DataHubAddr>
            <DataHubPort>10000</DataHubPort>
            <LogHostName>true</LogHostName>
            <LogID>MyLog</LogID>
            <facility>USER</facility>
            <layout>
                <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </layout>
        </appender>

        <root level="debug">
            <appender-ref ref="LE" />
        </root>
    </configuration>

The extra parameters are the following,
```
 <IsUsingDataHub>True</IsUsingDataHub>: Sent to a DataHub instance if true.
 <DataHubAddr>localhost</DataHubAddr>: The IP of the DataHub instance that we will connect to.
 <DataHubPort>10000</DataHubPort>: The Port of the DataHub instance that we will connect to.
 <LogHostName>true</LogHostName>: Prefixes log messages with a HostName
 <HostName>MyHost</HostName>: The HostName to prefix each log message with. If not set will be automatically detected.
 <LogID>MyLog</LogID>: The LogID to be prefixed with each log message. If not set it will not be logged.
```
Logging Messages
----------------

With that done, you are ready to send logs to Logentries.

In each class you wish to log from, enter the following using directives at the top if not already there:

    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;

Then create this object at class-level:

    private static Logger log = LoggerFactory.getLogger("logentries");

Now within your code in that class, you can log using logback as normal and it will log to Logentries.

Example:

    log.debug("Debugging Message");
    log.info("Informational message");
    log.warn("Warning Message");