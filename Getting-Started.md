If you are new to EvoSuite, this is a quick guide to get you started. A more advanced guide can be found [here](http://www.evosuite.org/documentation/tutorial-part-1/).

# Overview and Requirements

The infrastructure you need to run EvoSuite is pretty simple:

* Java 8 JDK
* EvoSuite itself
* Compiled Java class(es) -- (EvoSuite does not require source code)
* [optional] EvoSuite IDE plugins

# Getting Evosuite

The latest release of EvoSuite can always be found on [Download EvoSuite](http://www.evosuite.org/downloads/) or [here](https://github.com/EvoSuite/evosuite/releases).

You can also clone and build the under-development version of EvoSuite, or download the latest build [here](http://latest.evosuite.org/) (This is not recommended).


# Generating Your First Test Suite

After downloading the _executable_ version of `evosuite.jar`, you can run EvoSuite on the command line using the general structure below:

```bash
java -jar evosuite.jar (action) <target> [options]
```

For example, if in your current directory, you have a sub-directory `classes` inside of which you have a compiled class file `HelloWorld.class`, you can generate a test suite for this class by executing:

```bash
java -jar evosuite.jar -generateSuite -projectCP "classes" -class HellWorld
```

For more details on the command line configurations, please visit [EvoSuite command-line tutorial](http://www.evosuite.org/documentation/commandline/).

## [Optional] IDE Plugins

If you are using an IDE, there are [experimental] EvoSuite plugins available:

* [Eclipse Plugin](http://www.evosuite.org/documentation/eclipse-plugin/)
* [IntelliJ Plugin](http://www.evosuite.org/documentation/intellij-idea-plugin/)