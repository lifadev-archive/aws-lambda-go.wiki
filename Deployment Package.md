<a id="top" name="top"></a>

> Although not required, we recommand you review [AWS Lambda Developer Guide][aws-lambda-guide] first.

This document explains how to build your Go code into a *single binary* for the 
[Lambda Execution Environment][aws-lambda-exec] and create a zipped package ready for deployment.

Prerequisites:
  1. [Setup Go Environment][golang-setup].
  2. [Setup Docker Engine][docker-setup].

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
## Project

> It's worth noting that files and folders names are customizable at your convenience.

To create a standard project layout for a Lambda function in Go:

1. Create a project directory `lambda`.

2. In the `lambda` directory, create a file `handler.go` with the following content:

  ```go
  package main

  import (
    "encoding/json"

    "github.com/eawsy/aws-lambda-go/service/lambda/runtime"
  )

  func handle(evt json.RawMessage, ctx *runtime.Context) (interface{}, error) {
    // Put your logic here
    return nil, nil
  }

  func init() {
    runtime.HandleFunc(handle)
  }

  func main() {}
  ```

3. Change directory to the project directory `lambda`.

3. Read below section to build and package the project.

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
## Package

As the Lambda execution environment may differ from your development environment, the easiest way to build and package
your Lambda function in Go is to use [**`eawsy/aws-lambda-go`**][eawsy-docker] Docker image.

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
### Overview

```sh
docker run --rm eawsy/aws-lambda-go -help

# Usage of /usr/local/bin/entrypoint:
#   -function string
#     	AWS Lambda function name (default "handler")
#   -handler string
#     	AWS Lambda handler name (default "handle")
#   -package string
#     	AWS Lambda package name (default "handler.zip")
#   -nopackage
#     	Only build and do not create AWS Lambda package
```

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
### Default

The following command builds and packages your Lambda function with default options.

```sh
docker run --rm -v $GOPATH:/go -v $PWD:/tmp eawsy/aws-lambda-go
```

- Lambda function name: `handler`
- Lambda handler name: `handle`
- Lambda binary: `handler.so`
- Lambda package: `handler.zip`

<kbd>![HelloWorld - Configure access](../raw/master/_asset/eawsy-helloworld-access.png)</kbd>

<kbd>![HelloWorld - Upload package](../raw/master/_asset/eawsy-helloworld-package.png)</kbd>

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
### Custom

You are free to use any combinations of the `-function`, `-handler` and `-package` options to customize above defaults.

Be aware that any changes will affect the Lambda configuration. Also, if you alter Lambda function name (`-function`)
and/or Lambda handler name (`-handler`), you must update the Lambda configuration accordingly.

You can also prevent the automatic creation of the final zipped package by using the `-nopackage` option. It then only
builds the Go code, creating a single binary called `handler.so`. Then, you can create a custom zipped package.

[aws-lambda-guide]: http://docs.aws.amazon.com/lambda/latest/dg/
[aws-lambda-exec]: http://docs.aws.amazon.com/lambda/latest/dg/current-supported-versions.html
[golang-setup]: https://golang.org/doc/install
[docker-setup]: https://docs.docker.com/engine/installation/
[eawsy-docker]: https://hub.docker.com/r/eawsy/aws-lambda-go/