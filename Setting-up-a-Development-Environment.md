## Setup

These instructions were tested on Linux Mint 19, and should be viable for any ubuntu/debian based distribution of Linux.

<!-- #### Install Java -->

<!-- You need to make sure that you have a compatible Java version-->

<!-- ```sh -->
<!-- ``` -->


#### Install pyenv and python3

See instructions [here](https://github.com/pyenv/pyenv)
```sh
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
source ~/.bashrc
pyenv install 3.7.4
```

#### Install sbt

See instructions [here](https://www.scala-sbt.org/download.html).  The following commands install SBT in `/opt/sbt`.
```sh
apt install scala
if [ ! -d /opt ] ; then sudo mkdir /opt; fi
curl -OL https://piccolo.link/sbt-1.3.13.tgz
sudo tar -C /opt -zxvf sbt-1.3.13.tgz
echo 'export PATH="$PATH:/opt/sbt/bin"' >> ~/.bashrc
export PATH="$PATH:/opt/sbt/bin"
```


#### Install yarn

Follow the instructions here: https://classic.yarnpkg.com/en/docs/install

## Install Vizier Stack

Run these commands in the working directory where you plan to edit Vizier.

#### Install and run Mimir v2

See instructions [here](https://github.com/UBOdin/mimir).  Make sure SBT is installed and on your path.
```sh
git clone https://github.com/UBOdin/mimir-caveats.git
cd mimir-caveats
sbt publishLocal
cd ..
git clone https://github.com/UBOdin/mimir-api.git
cd mimir-api
sbt compile
```

Run Mimir-Vizier with
```sh
sbt run
```

You can test that the Mimir server is running with:
```sh
curl http://localhost:8089
```

##### Other Useful Hints for Scala Development
* SBT can be painfully slow.  Just type `sbt` to get into interactive mode... it's a bit faster.
* If that's not fast enough, try [bloop](https://scalacenter.github.io/bloop/).  It requires a little more setup, but makes compiling a lot smoother.
* [Scala Metals](https://scalameta.org/metals/) integrates nicely with most popular Code Editors and IDEs.


#### Install, Configure, and Build Vizier-UI

See instructions [here](https://test-vizier-db.readthedocs.io/en/latest/install.html#install-manually).
```sh
cd web-api-async
git clone https://github.com/VizierDB/web-ui
cd web-ui
yarn install
```

Most UI configuration is in the file `public/env.js`.  The key thing to edit is the API URL, which should point at wherever the API server is being hosted.  The configuration listed above would place it here:
```sh
  API_URL: 'http://localhost:5000/vizier-db/api/v1/'
```

Build the UI:
```sh
yarn build
```

#### Install and run Vizier-API

See instructions [here](https://test-vizier-db.readthedocs.io/en/latest/install.html#install-manually) and [here](https://github.com/VizierDB/web-api-async).
```sh
git clone https://github.com/VizierDB/web-api-async.git --branch mimir-api-integration
cd web-api-async
pyenv local 3.7.4
pip install wheel
pip install git+https://github.com/VizierDB/Vistrails.git
pip install -r requirements.txt
pip install -e .
```

Instructions on configuring Vizier-API can be found [here](https://github.com/VizierDB/web-api-async/blob/master/doc/configuration.md).  Configuration is done through environment variables, so the easiest thing to do is create a launcher script such as the one below.  This will need some massaging if you want to put your development server behind a proxy.

For that create a script in the `web-api-async` main folder with the content shown below, e.g., call it `vizier.sh`.

```sh
#!/bin/bash

#
# For instructions on configuring this script, see
# https://github.com/VizierDB/web-api-async/blob/master/doc/configuration.md
#

export VIZIERSERVER_ENGINE="MIMIR"
export VIZIERSERVER_NAME="Vizier"
export VIZIERSERVER_BASE_URL="http://localhost"
export VIZIERSERVER_SERVER_PORT="5000"
export VIZIERSERVER_SERVER_LOCAL_PORT="5000"
export VIZIERSERVER_MAX_UPLOAD_SIZE="16777216"
export VIZIERSERVER_DEBUG="True"
export VIZIERENGINE_DATA_DIR="./vizier"
export VIZIERSERVER_PACKAGE_PATH="./resources/packages/common:./resources/packages/mimir"
export VIZIERSERVER_PROCESSOR_PATH="./resources/processors/common:./resources/processors/mimir"
export VIZIERSERVER_APP_PATH="/vizier-db/api/v1"

# The following line assumes web-ui is in the same directory as web-api-async
export WEB_UI_STATIC_FILES=`pwd`"/web-ui/build/"

if [ ! -d $WEB_UI_STATIC_FILES ]; then
    echo "Did not find static web pages from Vizier web-ui at ${WEB_UI_STATIC_FILES}"
    exit 1
fi

export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
if command -v pyenv 1>/dev/null 2>&1; then
  eval "$(pyenv init -)"
fi


cd $(dirname $0)
FLASK_APP=vizier.wsgi:app flask run
```

This script, when run with `./vizier.sh` from the `web-api-async` folder will start an API server on port `5000`.  You can test to see that the server is running with:

```sh
curl http://localhost:5000
```

You should now be able to connect to the Vizier UI at http://localhost:5000/vizier-db/api/v1/web-ui/vizier-db
