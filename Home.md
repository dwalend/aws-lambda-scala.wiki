Welcome to the aws-lambda-scala wiki!

In this project I hope to use Scala to program AWS Lambda and get it to do something.

The plan:

Send json into Amazon API gateway, trigger a lambda function written in Scala using case classes, reply with json.

Make calls to AWS Lambda via Amazon's API Gateway. http://docs.aws.amazon.com/apigateway/latest/developerguide/getting-started.html

Start at http://docs.aws.amazon.com/lambda/latest/dg/getting-started.html

Follow http://docs.aws.amazon.com/lambda/latest/dg/with-on-demand-https.html

Follow http://docs.aws.amazon.com/lambda/latest/dg/java-programming-model.html for Java.

Take ideas from https://aws.amazon.com/blogs/compute/writing-aws-lambda-functions-in-scala/ if I need them.

Use Scala's @BeanProperty and AWS' default to convert to and from json. http://alvinalexander.com/scala/scala-javabeans-beanproperty-annotation

Stretch goals:

Store something in dynamodb

Cheezy front-end browser app for discovering a social network

Get AWS Lambda to work with scala.js -compiled javascript code