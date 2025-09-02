Created the following lambda in main.go
```
package main

import (
	"context"
	"fmt"

	"github.com/aws/aws-lambda-go/events"
	"github.com/aws/aws-lambda-go/lambda"
)

// handler processes SQS messages.
func handler(ctx context.Context, sqsEvent events.SQSEvent) error {
	for _, message := range sqsEvent.Records {
		fmt.Printf("Processing message ID: %s, Body: %s\n", message.MessageId, message.Body)
		// Add your message processing logic here
	}
	return nil
}

func main() {
	lambda.Start(handler)
}

```

Should be named bootstrap in go.mod file
```
module example.com/bootstrap

go 1.24.6

require (
	github.com/aws/aws-lambda-go v1.49.0 // indirect
	github.com/aws/aws-sdk-go v1.55.8 // indirect
	github.com/aws/aws-sdk-go-v2 v1.38.3 // indirect
	github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream v1.7.1 // indirect
	github.com/aws/aws-sdk-go-v2/internal/configsources v1.4.6 // indirect
	github.com/aws/aws-sdk-go-v2/internal/endpoints/v2 v2.7.6 // indirect
	github.com/aws/aws-sdk-go-v2/service/lambda v1.77.2 // indirect
	github.com/aws/smithy-go v1.23.0 // indirect
	github.com/jmespath/go-jmespath v0.4.0 // indirect
)
```
Build artifact
```
# Environt variables required
GOARCH=amd64 GOOS=linux go build
zip myFunc.zip bootstrap  
```

Create an SQS Queue

Create execution role for lambda (should be more refined)

<img width="735" height="682" alt="image" src="https://github.com/user-attachments/assets/e3b14fd7-a3c1-4aaf-89ca-b157c6a8ff4b" />

Lambda should be triggered by SQS for this example

<img width="1218" height="425" alt="image" src="https://github.com/user-attachments/assets/bab8fcae-3cd8-4984-a04d-2d0311c046ab" />

Send message on SQS Queue

<img width="823" height="689" alt="image" src="https://github.com/user-attachments/assets/6b63f237-a7d8-4039-901f-fc55089752f7" />

