QtWebDriver can be deployed using this [Dockerfile](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/docker/Dockerfile).

### Pull
The latest image is available on [Dockerhub](https://hub.docker.com/r/hekra01/qtwebdriver).
```
$ docker pull hekra01/qtwebdriver
```

### Build
The Dockerfile build QtWebdriver for Qt5.4.

The supported build arguments are:
* QPA_PLATFORM: specifies the QPA platform, and defaults to `offscreen` for headless testing

e.g: Build image:
```
$ docker build --rm=true --no-cache -t qtwebdriver docker
```
### Run
The Dockerfile runs the `WebDriver` on the default port `9517`.

The usual [WebDriver command line parameters](Command-Line-Switches) are accepted by the container.

### Examples
* Run QtWebDriver in `verbose` mode on the default webdriver port `9517` and map to host port `9530`.
```
$ docker run -ti --rm -p 9530:9517 qtwebdriver:latest --verbose
```
* Run QtWebDriver in `verbose` mode on port `9520` and map to host port `9530`.
```
$ docker run -ti --rm -p 9530:9520 qtwebdriver:latest --port 9520 --verbose
```