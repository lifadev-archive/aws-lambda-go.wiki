<a id="top" name="top"></a>

Welcome to **`eawsy/aws-lambda-go`** - A fast and clean way to execute Go on AWS Lambda.

This wiki is the main source of documentation for developers working with or contributing to the project.

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Summary

[AWS Lambda][aws-lambda-home] lets you run code without provisioning or managing servers. For now it only supports 
Node.js, Python and Java. This project provides [Go][golang-home] support *without spawning a process*.

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Guide

> Although not required, we recommand you review [AWS Lambda Developer Guide][aws-lambda-guide] first.

- [Getting Started](Getting Started) - Create and test a simple Hello World Lambda function in Go.
- [Programming Model](Programming Model) - Understand core concepts when authoring Lambda functions in Go.
- [Deployment Package](Deployment Package) - Learn how to build and package a Lambda function in Go.

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Preview

```sh
go get -u -d github.com/eawsy/aws-lambda-go/...
```

```go
package main

import (
  "encoding/json"

  "github.com/eawsy/aws-lambda-go/service/lambda/runtime"
)

func handle(evt json.RawMessage, ctx *runtime.Context) (interface{}, error) {
  return "Hello, World!", nil
}

func init() {
  runtime.HandleFunc(handle)
}

func main() {}
```

```sh
docker pull eawsy/aws-lambda-go
docker run --rm -v $GOPATH:/go -v $PWD:/tmp eawsy/aws-lambda-go
```

```sh
aws lambda create-function \
  --function-name preview-go \
  --runtime python2.7 --handler handler.handle --zip-file fileb://handler.zip \
  --role arn:aws:iam::AWS_ACCOUNT_NUMBER:role/lambda_basic_execution

aws lambda invoke --function-name preview-go output.txt
```

<kbd>![Preview](raw/master/_asset/eawsy-preview.png)</kbd>

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Support

  - [Contact us](Contact) and community members through various channels.
  - [Hire us][eawsy-hire-us] to help you build modern applications on AWS.

[golang-home]: https://golang.org/
[aws-lambda-home]: https://aws.amazon.com/lambda/
[aws-lambda-guide]: http://docs.aws.amazon.com/lambda/latest/dg/
[eawsy-hire-us]: https://docs.google.com/forms/d/e/1FAIpQLSfPvn1Dgp95DXfvr3ClPHCNF5abi4D1grveT5btVyBHUk0nXw/viewform
