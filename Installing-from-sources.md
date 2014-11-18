## Prerequisites

The Cascades framework requires the latest stable Go release. If you don't have Go installed, read the official [Go installation guide](http://golang.org/doc/install). 

Then you need to [download](http://zeromq.org/intro:get-the-software) ZeroMQ or install using the package manager of your choice (e.g. `brew install zmq` under OSX)

All Go dependencies are shipped with the source code (vendored with [godep](https://github.com/tools/godep)).



## Building runtime

Create a folder for your installation and change to it (all subsequent commands should be executed from this folder):

```
mkdir cascades-fbp
```

Checkout the sources from Github treating the current folder as a GOPATH directory:

```
GOPATH=`pwd` go get -d github.com/cascades-fbp/cascades.git
```

Compile the runtime CLI:

```
GOPATH=`pwd` go install github.com/cascades-fbp/cascades/cmd/...
```

## Building core components

Create a directory for the components:

```
mkdir components
```

and then for every component you want to build execute the following command as shown for the `ticker` component:

```
GOPATH=`pwd` go build -o components/core/ticker github.com/cascades-fbp/cascades/components/core/ticker
```

## What's next?

Now you have a custom build of Cascades framework. The next step is to proceed to [Getting Started](Getting-started) guide and follow the tutorial.