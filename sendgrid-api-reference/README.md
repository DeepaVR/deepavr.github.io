# SendGrid v3 API Reference
### Overview
The SendGrid v3 REST API enables you to integrate your tech stack to send bulk transactional emails programmatically and monitor email deliverability and performance metrics on high-volume traffic. This reference covers the primary endpoint for sending mail.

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
The Mail Send endpoint enables user to send transactional and bulk emails to one or more recipients.
This endpoint accepts a JSON payload that specifies the below core details of the email(s) to be sent:
- sender
- recipient
- subject
- content
User can schedule the emails to avoid peak times. It also supports more advanced features like personalizations, attachments, and dynamic templates( to choose audience, customize content with a preformatted design).

Operation `POST`
Endpoint `/v3/mail/send`
Headers:
Authorization: Bearer Token. In the Token field, insert your full SENDGRID_API_KEY:
Content-Type: application/JSON

Parameters

| Parameter | Type | Required/Optional |
| --- | --- | --- | ---|
| personalizations | array of objects | Required |
| from  | object | Required |

Example JSON Request in payload
```
{
    "from":{
        "email":"vrdeepa84@gmail.com"
    },
    "subject": "Appointment Reminder mail for *patient*",
    "content":[
        {
            "type": "text/html",
            "value": "<p> Your appointment with *doctor* is on *apptdt* </p> Thanks!<p>"
        }
    ],
    "personalizations": [
        {
            "to": [
                {
                    "email": "sreefx@gmail.com",
                    "name": "sree"
                }
            ],
            "substitutions": {
                "*patient*": "Lisa",
                "*apptdt*": "January 13, 2027",
                "*doctor*": "Dr. John"
            }
        }
    ]
}
```

Example Response


Status Codes

| Code | Response |
| --- | --- |
| 202 | Accepted |
| 400 | invalid request |
| 401 | authorization required |
| 403 | access forbidden |
| 404 | not found |
| 405 | method not allowed |
| 413 |  content too large |
| 500 | internal server error |

## Error Handling
The SendGrid API returns standard HTTP status codes and structured error responses in JSON format.

### Error Response Format

### Common Errors

Cause:
Solution:


Best Practices
limit ?
pagination
secure token storage
request timeouts
caching?

Conclusion?

key takeaways

Additional Resources:


