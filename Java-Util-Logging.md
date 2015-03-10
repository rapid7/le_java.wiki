[![Build Status](https://travis-ci.org/logentries/le_java.png?branch=master)](https://travis-ci.org/logentries/le_java)
Java Util Logging
=================

First add a dependency on the le_java library, maven users copy the following into your pom.xml.

    <dependency>
        <groupId>com.logentries</groupId>
        <artifactId>logentries-appender</artifactId>
        <version>1.1.29</version>
    </dependency>

You will need to include your logging token, port, endpoint and formatter in a properties file,
a sample is included in this repository [here](https://raw.githubusercontent.com/logentries/le_java/master/configFiles/logging.properties.example).

    handlers = com.logentries.jul.LogentriesHandler
    .handlers = com.logentries.jul.LogentriesHandler
    
    com.logentries.jul.LogentriesHandler.token = aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
    com.logentries.jul.LogentriesHandler.port = 10000
    com.logentries.jul.LogentriesHandler.host = data.logentries.com
    com.logentries.jul.LogentriesHandler.formatter = java.util.logging.SimpleFormatter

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