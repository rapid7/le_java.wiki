[![Build Status](https://travis-ci.org/rapid7/r7insight_java.png?branch=master)](https://travis-ci.org/rapid7/r7insight_java)
Java Util Logging
=================

First add a dependency on the r7insight_java library, maven users copy the following into your pom.xml.

    <dependency>
        <groupId>com.rapid7</groupId>
        <artifactId>r7insight_java</artifactId>
        <version>RELEASE</version>
    </dependency>

You will need to include your logging token, port, endpoint and formatter in a properties file,
a sample is included in this repository [here](https://raw.githubusercontent.com/rapid7/r7insight_java/master/configFiles/logging.properties.example).

    handlers = com.rapid7.jul.LogentriesHandler
    .handlers = com.rapid7.jul.LogentriesHandler
    
    com.rapid7.jul.LogentriesHandler.token = aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
    com.rapid7.jul.LogentriesHandler.port = 10000
    com.rapid7.jul.LogentriesHandler.host = data.logentries.com
    com.rapid7.jul.LogentriesHandler.formatter = java.util.logging.SimpleFormatter

You will need these imports.
	
	import java.util.logging.LogManager;
	import java.util.logging.Logger;

Get a LogManager.

	private static LogManager logManager = LogManager.getLogManager();

Configure the log manager with the properties file, it will point it at the LogentriesHandler class.

	InputStream is = new FileInputStream("src/main/resources/logging.properties");
	logManager.readConfiguration(is);

Get the logger.

	Logger log = logManager.getLogger("global");
	
Use it to send logs.
	
	log.info("logging message goes here");