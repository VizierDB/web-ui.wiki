## Install Prerequisites

### Ubuntu

```
$> sudo apt install python2.7 python-pip openjdk-8-jre
$> pip2 install setuptools wheel
```

### macOS

You will need to download and install [Java JDK-8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (v9 or higher will not work with Spark)

##### With Homebrew
```
$> brew install python@2 
$> pip2 install setuptools wheel
```

##### With MacPorts
```
$> sudo port install py27-pip
$> pip2 install setuptools wheel
```

-----

## Install Vizier

```
$> pip2 install vizier-webapi
```
You may need to add your user bin directory (typically `~/.local/bin`) to your `PATH` environment variable

## Run
```
$> vizier
```

-----

## FAQ

#### How do I uninstall Vizier?
```
$> pip2 uninstall vizier-webapi
$> rm -r ~/.cache/coursier
```

#### I get a bunch of goop saying "java.lang.IllegalArgumentException"

Spark (until very recently) did not support Java runtime version 9 or higher.  Your java version is too high.  You will need to install an earlier version (different versions of java can co-exist).  You can download Java 8 from [here](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
