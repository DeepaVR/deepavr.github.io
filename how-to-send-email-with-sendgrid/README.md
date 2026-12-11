[← Back to Home](../README.md)


# How to Send an Email via SendGrid API using Postman
{: .no_toc}

### Table of Contents
{: .no_toc}
* TOC
{:toc}

### Objective
This guide shows you how to send a transactional email through the SendGrid v3 API using Postman.

### Prerequisites
- **Install Postman**
- **Create a Twilio SendGrid account:**      
To begin using SendGrid, create an account using the free trial option:
1. Navigate to [sendgrid.com](https://sendgrid.com/) and select **Start for free**.
2. Follow the setup wizard to configure your Twilio account, which grants access to SendGrid and other Twilio products.

- **Create an API Key**      
Once logged in, from SendGrid Dashboard, go to **Settings>API Keys>** select **Create API Key** to generate a new API Key.       
   
   ![Alt text](Create_API_Key_Img.png)
   
   ⚠️**Note**: You need to copy and save this API key elsewhere, as you will never see it again.
   

- **Complete Sender Authentication**      
From SendGrid Dashboard, go to **Settings>Sender Authentication** select **Verify a Single Sender** to verify the sender email address.      
   
   ![Alt text](SenderAuth_Image.png)
   

### Authentication
The SendGrid API uses standard Twilio SendGrid API keys for authentication and authorization.
1. Configure `bearerToken` as the environment variable with newly generated API key as the value in a new environment created named **SendGrid**.
     ![Alt text](Postman_Config.png)
   
2. Include this environment variable in the Authorization header of every API request.

     ![Alt text](PostmanAuthorizationEnvVar.png)

      ⚠️ **Security Warning:** Never commit tokens directly to public repositories or hardcode them in your code for security reasons. Use environment variables to store tokens safely.


### Getting started in Postman
To create a test email using the SendGrid API in Postman, you'll need to use the API endpoint along with your SendGrid API key. Below is a basic example of how you can structure the request in Postman:
  
- **Endpoint Header:** `POST https://api.sendgrid.com/v3/mail/send`
- **Authorization:** {% raw %}`Bearer {{bearerToken}}`{% endraw %}
- **Content-Type:** `application/json`
  

**Body:** Select the raw format and choose JSON.

   ![Alt text](PostmanBody.png)
  
##### Example JSON Request in payload (*Copy this code*):
```
{
    "from":
    {
        "email":"sender@example.com"
    },
    "subject": "Appointment reminder mail for *patient*",
    "content":
    [
          {
              "type": "text/html",
              "value": "<p> Your appointment with *doctor* is on *appointmentdate*. Thanks!</p>"
          }
      ],
    "personalizations":
   [
        {
            "to":
           [
                {
                    "email": "recipient@example.com",
                    "name": "Dorothy"
                }
            ],
            "substitutions":
           {
                "*patient*": "Dorothy",
                "*appointmentdate*": "January 13, 2027",
                "*doctor*": "Dr. John Honai"
            }
        }
    ]
}
```
**Note:** Ensure the 'from' email address is verified via Sender Authentication in your SendGrid account settings.


#### How to Execute the request in Postman:
  1. Select the **SendGrid** environment with API key set to the environment variable `bearerToken`.
  2. Open your configured request tab and click **Send** in Postman to execute the request.

      ![Alt text](PostmanSend.png)


This example demonstrates a basic email payload using an HTML content type. To support advanced functionality, you can extend the JSON request body to include CC/BCC recipients, and file attachments.



#### API Response
##### Successful requests response
- Successful requests return a `202 Accepted` status code and an empty response body.

   ![Alt text](SuccessResponse.png)


- The resulting email example in the recipient's inbox:

     ![Alt text](MailReceived.png)


##### Failed requests response
- Failed requests return an error status code and the failure reason message in the response body.

   ![Alt text](ErrorResponse.png)


##### Response Codes

| Status Code | Status | Description |
| --- | --- | --- |
| 202 | Success | Accepted |
| 400 | Error | Bad request |
| 401 | Error | Requires authentication |
| 429 | Error | Too many requests. Rate limit exceeded. |
| 500 | Error | Internal server error |


[← Back to Home](../README.md)
