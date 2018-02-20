Welcome to the cmd-deployer wiki!

# About the project
This is nothing more than a test project able to deploy, undeploy, run, shutdown and check pulse of a WAR-packaged webapp. Specifically this version is tuned for Tomcat 9, but it is flexible enough to be re-fitted for any other application server.

# Building the project
Build is straighforward. Simpy clone the project, navigate to the root and enter _gradlew build_ in the command line.

# Usage
Project has a default config file shipped with it, but that can be overriden by other config file or with explicit cmd arguements. The only arguement that is mandatory to use is --action or -a which can take values of:
* deploy
* undeploy
* start
* shutdown
* check
* nothing

## Using the default config
To start an app using the default configuration simply type:
`java command-line-deployer-xxx --action deploy`
This will take a war file from the preconfigured location and copy and run it to the preconfigured Tomcat location.

## Using custom config file
Of course you may want to use your own config file. To do this:
`java command-line-deployer-xxx --config my-config.properties --action deploy`
Please note that the path to config file is relative to the classpath!

## Passing explicit arguements
You may want to pass arguements explicitly instead of using a config file - or even override default properties. These arguements can be used:
* host
* port
* artifacthome
* artifactname
* serverhome

E.g.
`java command-line-deployer-xxx --action deploy -artifacthome /usr/tmp` 