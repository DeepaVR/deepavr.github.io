# SendGrid v3 API Reference
### Overview
The SendGrid v3 REST API enables you to integrate your tech stack to send bulk transactional emails programmatically and monitor email deliverability and performance metrics on high-volume traffic. User can schedule the emails to avoid peak times. It also supports more advanced features like personalizations, attachments, and dynamic templates( to choose audience, customize content with a preformatted design). This reference covers the primary endpoint for sending mail.

Base URL: `https://api.sendgrid.com`

API Version: REST API v3

### Pre-requisites
- Create a Twilio SendGrid account
- Create an API Key
- Require Sender Authentication

### Authentication
The SendGrid APIs require API key for authentication and authorization. Set the API key created as a Bearer token in the Authorization header of the API requests.

#### Generate a new API Key
From SendGrid Dashboard->Settings menu->API Keys sub menu-> select **Create API Key** button to generate a new API Key

⚠️ You need to Copy and Save this API key else where, as you will never see it again.

#### Using the API Key
Configure `bearerToken` as the environment variable with newly generated API key as the value. Include this bearer token in the Authorization header of every API request as below:
  `Authorization: Bearer {{bearerToken}}`
  
⚠️ Security Warning: Never commit tokens directly to public repositories or hardcode them in your code for security reasons. Use environment variables to store tokens safely.

####  Sender Authentication
From SendGrid Dashboard->Settings menu->Sender Authentication sub menu-> select **Verify a Single Sender** button to verify the sender email id.

### Endpoint
#### Mail Send
The Mail Send endpoint enables user to send bulk emails to one or more recipients.

Operation `POST`
Endpoint `/v3/mail/send`
Headers:
Authorization: Bearer Token
Content-Type: application/JSON

#### Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | ---|
| personalizations | array of objects | Yes | contain objects: to, from, content and string: subject |
| to  | object | Yes | contains at least one recipient email address |
| from  | object | Yes | contains  at least one sender address |
| subject  | string | No | contains a string |
| content  | object | No | contains the "type" and "value" |

Example JSON Request in payload:
```
{
    "from":{
        "email":"sender@gmail.com"
    },
    "subject": "Appointment Reminder mail for *patient*",
    "content":[
        {
            "type": "text/html",
            "value": "<p> Your appointment with *doctor* is on *appointmentdate* </p> Thanks!<p>"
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
Note: Ensure the from email address is verified via Sender Authentication in your SendGrid account settings.

This example demonstrates a basic email payload using a plain text content type. To support advanced functionality, you can extend the JSON request body to include HTML content, CC/BCC recipients, and file attachments.

Response Fields

| Field | Type | Description |
| --- | --- | --- |
| errors |  array of objects | contain strings: message, field and object: help |
| message |  string | contains error message, if any |
| field |  string | when applicable, contains the specific request parameter identified responsible for the error |
| help |  object | when applicable, contains the helper text to troubleshoot the error |

Response Codes

| Status Code | Status | Description |
| --- | --- | --- |
| 202 | Success | Accepted |
| 400 | Error | Bad request |
| 401 | Error | Requires authentication |
| 403 | Error | Too many bad requests. Temporary block |
| 500 | Error | Internal server error |


##Example JSON Responses
- Successful requests return a `202 Accepted` status code and an empty response body.

### Error Response Format
The SendGrid API returns standard HTTP status codes and structured error responses in JSON format.
- Mail Send bad response (Error Code : 400)
  ```
  {
  "errors": [
    {
      "message": "invalid request",
      "field": "null"
    }
  ]
  }
  ```

- Mail Send unauthorized response (Error Code : 401)
  ```
  {
  "errors": [
    {
      "message": "authorization required",
      "field": "null"
    }
  ]
  }
  ```

- Mail Send forbidden response (Error Code : 403)
  ```
  {
  "errors": [
    {
      "message": "access forbidden",
      "field": "null"
    }
  ]
  }  
  ```

- Mail send internal server error response (Error Code : 500)
  ```
  {
  "errors": [
    {
      "message": "internal server error"
    }
  ]
  }
  ```


