[← Back to Home](../README.md)


# How to Send an Email via SendGrid API using Postman

### Objective
This guide shows you how to send a transactional email through the SendGrid v3 API using Postman.

### Prerequisites
- **Create a Twilio SendGrid accoun:**
To begin using SendGrid, create an account using the free trial option:
1. Navigate to [sendgrid.com](https://sendgrid.com/) and select **Start for free**.
2. Follow the setup wizard to configure your Twilio account, which grants access to SendGrid and other Twilio products.

- **Create an API Key**
1. Once logged in, from SendGrid Dashboard->Settings menu->API Keys sub menu-> select **Create API Key** button to generate a new API Key
⚠️*Note: You need to Copy and Save this API key elsewhere, as you will never see it again.*

- **Require Sender Authentication**
1. Next navigate to the menu item **Sender Authentication** under **Settings** itself.
2. Click the **Verify a Single Sender** button to verify the sender email id.

### Authentication
The SendGrid API uses standard Twilio SendGrid API keys for authentication and authorization. Include the API key created, as a Bearer token in the Authorization header of the API requests. Set the `bearerToken` variable as the environment variable in the **SendGrid** environment, then send it as:
  `Authorization: Bearer {{bearerToken}}`
⚠️ **Security Warning:** Never commit tokens directly to public repositories or hardcode them in your code for security reasons. Use environment variables to store tokens safely.

  ### Getting started in Postman
  To create a test email using SendGrid API in Postman, you'll need to use the API endpoint along with your SendGrid API key. Below is a basic example of how you can structure the request in Postman. How to set up the request:
  
- Endpoint Header: `POST https://api.sendgrid.com/v3/mail/send`
- Authorization: Bearer YOUR_API_KEY
- Content-Type: application/json

  Body:
  Select the raw format and choose JSON:
  Example JSON body for a basic email:
  
##### Example JSON Request in payload:
```
{
    "from":{
        "email":"sender@gmail.com"
    },
    "subject": "Appointment Reminder mail for *patient*",
    "content":[
        {
            "type": "text/html",
            "value": "<p> Your appointment with *doctor* is on *appointmentdate*. Thanks!</p>"
        }
    ],
    "personalizations": [
        {
            "to": [
                {
                    "email": "recipient@gmail.com",
                    "name": "Dorothy"
                }
            ],
            "substitutions": {
                "*patient*": "Dorothy",
                "*appointmentdate*": "January 13, 2027",
                "*doctor*": "Dr.John Honai"
            }
        }
    ]
}
```
According to our documentation only four items are required to do a basic test for this endpoint. The "personalizations" object containing:
1. A "To" object containing at least one recipient email address
2. The "From" object containing at least one sender address
3. A "Subject" object containing a string
4. The "Content" object containing the "Type" and "Value"

**Note:** Ensure the 'from' email address is verified via Sender Authentication in your SendGrid account settings.

  1. Select the **SendGrid** environment with API key set to the environment variable `bearerToken`.
  2. Open a request in this collection and click **Send** button in Postman to execute the request.

This example demonstrates a basic email payload using an HTML content type. To support advanced functionality, you can extend the JSON request body to include CC/BCC recipients, and file attachments.

How to send a test email using curl command
Please make sure to have curl installed and properly configured on your system to execute below-mentioned command.

You can send an email using SendGrid's API with curl by making a POST request to SendGrid's mail sending endpoint.

You'll need to replace "YOUR_API_KEY", "from@example.com", "to@example.com", "Subject", and "Your email content" with your actual API key, sender email, recipient email, email subject, and email content respectively.

Example of a curl command
bash
```
curl -X "POST" "https://api.sendgrid.com/v3/mail/send" \
     -H 'Authorization: Bearer YOUR_API_KEY' \
     -H 'Content-Type: application/json' \
     -d $'{
  "personalizations": [
    {
      "to": [
        {
          "email": "to@example.com"
        }
      ],
      "subject": "Subject"
    }
  ],
  "from": {
    "email": "from@example.com"
  },
  "content": [
    {
      "type": "text/plain",
      "value": "Your email content"
    }
  ]
}'
```

#### API Response
Successful requests return a `202 Accepted` status code and an empty response body.


##### Response Codes

| Status Code | Status | Description |
| --- | --- | --- |
| 202 | Success | Accepted |
| 400 | Error | Bad request |
| 401 | Error | Requires authentication |
| 429 | Error | Too many requests. Rate limit exceeded. |
| 500 | Error | Internal server error |


[← Back to Home](../README.md)

[← Back to Home](../README.md)
