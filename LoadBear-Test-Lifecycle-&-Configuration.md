# Summary
LoadBear provides flexible configuration system for running and monitoring the JMeter test lifecycle. Through the use of configuration for different stages of a test, a Tester may inject custom dependencies using JMeter Plugin Manager, Maven, HTTP downloads and more. By default LoadBear will take any JMeter test and inject a standard set of configuration for a BackendListener. Some Jmeter tests may be require additional setup or configuration. Namely, tests are likely to require JMeter plugins that are not part of the standard JMeter distribution.
# Configuration Lifecycle
The LoadBear test lifecycle allows configuration and/or actions to be injected into a test. If a `main.ini` file is found in the TEST_HOME location it will be used to pull configuration during each stage of the test. Sections representing stages are enclosed within `[]`.
## Global Stage `[global]`
The global stage allows shell variables and other parameters to be set as soon as the LoadBear engine process is started. These variables are available to use in other stage configuration.
## Setup Stage `[setup]`
After the LoadBear Engine is initialized and before it launches the JMeter test it will process configuration directives to allow for additional dependencies to be resolved. For example, downloading a CSV file, installing plugins, etc.
## Tear Down Stage `[teardown]`
After the JMeter test process has exited, commands in this stage section will be executed.
# LoadBear Configuration File
    ; ########## Global Variables ##########
    [global]
    JMETER_HOME=/jmeter
    TEST_HOME=~/
    LOGS_HOME=${TEST_HOME}/logs

    ; ########## Setup Stage ##########
    [setup]

    ; # Just the JMeter Plugin Manager CLI to install non-core plugins
    ; # You must specify all dependencies, unlike the JMeter Plugin Manager UI where 
    ; #   you can simply specify the top-level package name
    DO_PLUGIN=true
    PLUGIN_LIST="jpgc-wsc=0.7,jpgc-dummy=0.4"

    ; # Download a file from an HTTP URL to a local path
    ; # DOWNLOAD_URL is a fully qualified URL
    ; # DOWNLOAD_DESTINATION is the path to save the downloaded file. If relative paths are 
    ; #   specified they are relative to the ${JMETER_HOME} location.
    DO_DOWNLOAD=true
    DOWNLOAD_URL=https://loadbear.io/libs/mylib.jar
    DOWNLOAD_DESTINATION=lib/ext

    ; # Perform a copy using COPY_ARGS to the COPY_DESTINATION path
    ; # COPY_ARGS are any linux cp command arguments. If relative paths are 
    ; #   specified they are relative to the ${TEST_HOME} location.
    ; # COPY_DESTINATION is the path to copy to. If relative paths are 
    ; #   specified they are relative to the ${JMETER_HOME} location.
    DO_COPY=true
    COPY_ARGS="*.jar"
    COPY_DESTINATION=lib/ext

    ; # Run a maven build. Typically to pull dependencies
    ; # MAVEN_POM is the maven pom file. If relative paths are 
    ; #   specified they are relative to the ${TEST_HOME} location. Default: main.pom
    ; # MAVEN_SETTINGS a maven settings file. Default will be to pull from central repo. Default: settings.xml
    ; # MAVEN_ARGS mvn cli arguments
    DO_MAVEN=true
    MAVEN_POM=main.pom
    MAVEN_SETTINGS=settings.xml
    MAVEN_ARGS="clean deploy"

    ; # Override the default LoadBear BackendListener configuration with a 
    ; #  user provided configuration.
    ; # JMX_OVERRIDES File containing overrides. It is important to know that all sub-elements
    ; #    of the path //jmeterTestPlan/hashTree/hashTree in this filewill be appended to 
    ; #    the same path in JMX_TESTFILE. Default: main-overrides.jmx
    ; # JMX_TESTFILE this is source main test file that will be used to generate the final 
    ; #    test file JMeter will run. Default: main.jmx
    DO_JMX=true
    JMX_OVERRIDES=main-overrides.jmx
    JMX_TESTFILE=main.jmx

    ; ########## Tear Down Stage ##########
    [teardown]

    ; # Execute a shell command as the jmeter process user
    ; # CMD_LINE: The command and arguments if any to execute
    DO_CMD=true
    CMD_LINE="echo $(uname -a)"
