## Install Prerequisites

### Ubuntu

```
$> sudo apt install python2.7 python-pip openjdk-8-jre
$> pip2 install setuptools wheel
```

### OSX

```
## With Homebrew
$> brew install python@2 
## With MacPorts
$> sudo port install py27-pip
## With Both
$> pip2 install setuptools wheel
```
You will also need to download and install [Java JDK-8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (v9 or higher will not work with Spark)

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

## Uninstall Vizier

```
$> pip2 uninstall vizier-webapi
$> rm -r ~/.cache/coursier
```
