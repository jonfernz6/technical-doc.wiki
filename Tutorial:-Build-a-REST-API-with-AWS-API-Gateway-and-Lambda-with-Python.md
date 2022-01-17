# Tutorial: Build a REST API with AWS API Gateway and Lambda with Python

## Overview
API Gateway is a powerful AWS service that allows you to host a REST endpoint that is backed by an AWS service (in this case, Lambda). 

In this step-by-step tutorial, you will be guided on how to create a REST Endpoint using API Gateway. Requests are served by a Lambda function. We start by creating a Lambda function and coding up a basic handler using Python (code below). 

From there, we create a API Gateway resource that acts as a public-facing REST Endpoint, which will be attached to the previously created Lambda function. 

Finally, we will test the configuration by invoking the REST endpoint through the browser and verify that the Lambda serves the content back.

### Prerequisites
The serverless tutorial assumes that you are familiar with the [AWS Console](https://aws.amazon.com/) and that you have the necessary IAM permissions set up.

If you are not signed up with an AWS account, first click on [Activate Your AWS Account](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/) and then [Create Your First IAM Admin User](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html) to follow detailed instructions on how to get started.

### Step-by-step guide
* [Create a Lambda function](#Create-a-Lambda-function) 
* [Code the Lambda function with Python](#Code-the-Lambda-function-with-Python)
* Create an API with Lambda
* Test the API
* Deploy the API
* Clean-up the console


## Create a Lambda function
### To create the Lambda function from scratch:
1. Open the Lambda console at [https://console.aws.amazon.com/lambda/](https://console.aws.amazon.com/lambda/).

2. Do one of the following:
	* If the welcome page appears, choose  **Get Started Now**  and then choose  **Create function**.
	* If the  **Lambda > Functions**  list page appears, choose  **Create function**.

3. Choose  **Author from scratch**.

4. In the  **Author from scratch**  pane, do the following:
	a.  For  **Function Name**, enter  `TransactionProcessor`  as the Lambda function name.
        
	b.  For  **Runtime**, choose Python 3.6.
        
    c.  For  **Execution role** under **Permissions**, choose  **Create a new role with basic Lambda permissions**.
        
    d.  For  **Role name**, enter a name for your role (for example,  `GetStartedLambdaIntegrationRole`).
        
    e.  Choose  **Create function**. 

## Code the Lambda function with Python

    import json
    
    print('Loading function')
    
    def lambda_handler(event, context):
	    #Parse out query string parameters
	    transactionID = event['queryStringParameters']['transactionId']
	    transactionType = event['queryStringParameters']['type']
	    transactionAmount = event['queryStringParameters']['amount']
	    
	  print('transactionId=' + transactionId)
	  print('transactionType=' + transactionType)
	  print('transactionAmount=' + transactionAmount)
	  
	  #Contruct the body of the response object
	  transactionResponse = {}
	  transactionResponse['transactionId'] = transactionId
	  transactionResponse['type'] = transactionType
	  transactionResponse['amount'] = transactionAmount
	  transactionResponse['message' = 'Hello from Lambda land'
	  
	  #Construct http response object
	  responseObject = {}
	  responseObject['statusCode'] = 200
	  responseObject['headers'] {}
	  responseObject['headers']['Content-Type'] = application/json
	  responseOnject['body'] = json.dumps(transactionResponse)
	  
	  #Return the response object
	  return responseObject
	  
	  
	  
	  	
	

