<a id="top" name="top"></a>

> Although not required, we recommand you review [AWS Lambda Developer Guide][aws-lambda-guide] first.

Exercise:
  1. Create a Hello World Lambda function using the Lambda console.
  2. Invoke the Lambda function manually using a sample event data.
  3. Verify execution results and logs created by the Lambda function.

Prerequisites:
  1. [Setup Go Environment][golang-setup].
  2. [Setup Docker Engine][docker-setup].
  3. [Setup AWS Account][aws-setup-account].
  4. [Setup AWS CLI][aws-setup-cli].

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
## Create a Hello World Lambda function

1. Retrieve SDK.

  ```sh
  go get -d github.com/eawsy/aws-lambda-go/...
  ```

2. Create project.

  ```sh
  mkdir hello-world-go
  cd hello-world-go
  ```

3. Create handler.

  ```go
  package main

  import (
    "encoding/json"
    "log"

    "github.com/eawsy/aws-lambda-go/service/lambda/runtime"
  )

  func handle(evt json.RawMessage, ctx *runtime.Context) (interface{}, error) {
    // log.Printf("Received event: %s\n", string(evt))
    var values map[string]string
    json.Unmarshal(evt, &values)
    log.Printf("value1 = %s\n", values["key1"])
    log.Printf("value2 = %s\n", values["key2"])
    log.Printf("value3 = %s\n", values["key3"])
    return values["key1"], nil // Echo back the first key value
    // return nil, errors.New("Something went wrong")
  }

  func init() {
    runtime.HandleFunc(handle)
  }

  func main() {}
  ```

4. Create package.

  ```sh
  docker run --rm -v $GOPATH:/go -v $PWD:/tmp eawsy/aws-lambda-go
  ```

5. Signin to [AWS Management Console][aws-console-signin].

6. Go to [Lambda > New function > Configure function][aws-console-lambda-create].

7. Configure runtime.

  <kbd>![HelloWorld - Configure runtime](../raw/master/_asset/eawsy-helloworld-runtime.png)</kbd>

8. Upload package.

  <kbd>![HelloWorld - Upload package](../raw/master/_asset/eawsy-helloworld-package.png)</kbd>

9. Configure access.

  <kbd>![HelloWorld - Configure access](../raw/master/_asset/eawsy-helloworld-access.png)</kbd>

10. Leave the default advanced settings values, and confirm the Lambda function creation.

  <kbd>![HelloWorld - Create function](../raw/master/_asset/eawsy-helloworld-created.png)</kbd>

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
## Invoke the Lambda function manually

1. Go to [Lambda > Functions > hello-world-go][aws-console-lambda-index].

2. Open the [Configure test event][aws-console-lambda-sample] modal from the Actions list. The following sample event 
   template appears in the window.
   
  ```json
  {
    "key3": "value3",
    "key2": "value2",
    "key1": "value1"
  }
  ```
  
  You can change key and values in the sample JSON, but don't change the event structure. If you do change any keys and
  values, you must update the sample code accordingly.

3. Save and test. AWS Lambda executes your function on your behalf. The handler in your Lambda function receives and 
   processes the sample event.

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
## Verify execution results and logs

  <kbd>![HelloWorld - Execution results](../raw/master/_asset/eawsy-helloworld-results.png)</kbd>

[aws-lambda-guide]: http://docs.aws.amazon.com/lambda/latest/dg/
[golang-setup]: https://golang.org/doc/install
[docker-setup]: https://docs.docker.com/engine/installation/
[aws-setup-account]: http://docs.aws.amazon.com/lambda/latest/dg/setting-up.html
[aws-setup-cli]: http://docs.aws.amazon.com/lambda/latest/dg/setup-awscli.html
[aws-console-signin]: https://console.aws.amazon.com/console/home
[aws-console-lambda]: https://console.aws.amazon.com/lambda/home
[aws-console-lambda-create]: https://console.aws.amazon.com/lambda/home#/create/configure-function
[aws-console-lambda-index]: https://console.aws.amazon.com/lambda/home#/functions/hello-world-go
[aws-console-lambda-sample]: https://console.aws.amazon.com/lambda/home#/functions/hello-world-go?eventModal=open