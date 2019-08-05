## Install Prerequisites

### Docker
See instructions [here](https://github.com/VizierDB/docker-desktop/blob/master/README.md)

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

### Windows 10
[Enable Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

[Install bash](https://www.microsoft.com/en-us/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab)
```
$> sudo apt install python2.7 openjdk-8-jre-headless
$> ln -s /usr/bin/python2.7 /usr/local/bin/python
$> curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
$> python get-pip.py
```
-----

## Install Vizier

```
$> pip2 install --user vizier-webapi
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

#### Why don't you support Java 11?

Spark, which we use for most data processing, [does not currently support Java JRE 9 or later](https://issues.apache.org/jira/browse/SPARK-24417).  We plan to add support for Java 11 as soon as Spark does.

#### Why don't you support Python 3?

We're [working on it](https://github.com/VizierDB/web-api-async/issues/5).


#### I get a bunch of goop saying "java.lang.IllegalArgumentException"

Spark [does not support Java JRE 9 or later](https://issues.apache.org/jira/browse/SPARK-24417).  You need Java JRE 8 installed (note that you can have multiple JREs installed at the same time).  You can download Java JRE 8 from [here](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
