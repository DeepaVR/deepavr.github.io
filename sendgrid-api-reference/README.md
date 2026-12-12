[← Back to Home](../README.md)

# SendGrid v3 API Reference
{: .no_toc}

**Table of Contents**
* TOC
{:toc}

## Overview
The SendGrid v3 REST API enables you to integrate your tech stack to send bulk transactional emails programmatically and monitor email deliverability and performance metrics on high-volume traffic. Users can schedule the emails to avoid peak times. It also supports more advanced features like personalizations, attachments, and dynamic templates (to choose audience, customize content with a preformatted design). This reference covers the primary endpoint for sending mail.

**Base URL:** `https://api.sendgrid.com`

**API Version:** REST API v3

## Pre-requisites
- Create a Twilio SendGrid account
- Create an API Key
- Complete Sender Authentication

## Authentication
The SendGrid APIs require API key for authentication and authorization. Set the API key created as a bearer token in the Authorization header of the API requests.

#### Generate a new API Key
From SendGrid Dashboard, go to **Settings>API Keys>** select **Create API Key** to generate a new API Key

⚠️ You need to copy and save this API key elsewhere, as you will never see it again.

#### Using the API Key
Configure `bearerToken` as the environment variable with newly generated API key as the value. Include this bearer token in the Authorization header of every API request.
  
⚠️ **Security Warning:** Never commit tokens directly to public repositories or hardcode them in your code for security reasons. Use environment variables to store tokens safely.

####  Sender Authentication
From SendGrid Dashboard, go to **Settings>Sender Authentication** select **Verify a Single Sender** to verify the sender email address.

## Endpoint
### Mail Send
The Mail Send endpoint supports high-throughput transactional email sending to more recipients.

- **Endpoint Header:** `POST https://api.sendgrid.com/v3/mail/send`
- **Authorization:** {% raw %}`Bearer {{bearerToken}}`{% endraw %}
- **Content-Type:** `application/json`

- **Rate limits**

  | Rate limit header | Value / Format | Description |
  | :--- | :--- | :--- |
  | `X-RateLimit-Limit` | `10000` (per second) | Maximum requests permitted in the current window. |
  | `X-RateLimit-Remaining` | `9999` *(integer)* | Remaining requests available in the current window before throttling occurs. |
  | `X-RateLimit-Reset` | `1734019200` *(Unix timestamp, UTC)* | Exact epoch time (in seconds) when the quota resets to the full limit. |

- **Payload constraints**
  - **Request rate:** Up to 10,000 requests per second
  - **Recipients:** Up to 1,000 recipients per request (across `to`, `cc`, and `bcc`)
  - **Payload size:** 30 MB maximum total message size (including headers, body, and attachments)      

#### API Request

##### API Request Parameters

| Parameter | Type | Required/Optional | Description |
| --- | --- | --- | ---|
| from  | object | Required | contains object email string |
| `from.email`  | string | Required | contains at least one sender address |
| subject  | string | Required | subject line of the email |
| content  | array of objects | Required | contains the 'type' and 'value' of the email body |
| `content.type`  | string | Required | type of the content of the email body |
| `content.value`  | string | Required | actual body content of the email |
| personalizations | array of objects | Required | contain objects 'to' and optional 'substitutions' |
| `personalizations.to`  | array of objects | Required | contain objects 'email' and 'name' |
| `personalizations.to.email`  | string | Required | contains at least one recipient email address |
| `personalizations.to.name`  | string | Optional | contains the display name of the email recipient |
| `personalizations.substitutions` | object | Optional | contains key-value pairs that dynamically replace placeholder tags in the email subject or content for each recipient. |



##### Example JSON Request in payload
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


This example demonstrates a basic email payload using an HTML content type. To support advanced functionality, you can extend the JSON request body to include CC/BCC recipients, and file attachments.

##### Example curl command
```
curl -X "POST" "https://api.sendgrid.com/v3/mail/send" \
     -H 'Authorization: Bearer YOUR_API_KEY' \
     -H 'Content-Type: application/json' \
     -d $'{
  "personalizations":
 [
    {
      "to":
     [
        {
          "email": "recipient@example.com",
          "name": "Dorothy"
        }
      ]
    }
  ],
  "from":
 {
    "email": "sender@example.com"
  },
  "subject": "Appointment reminder mail for Dorothy",
  "content":
 [
    {
      "type": "text/html",
      "value": "<p>Your appointment with Dr. John Honai is on January 13, 2027. Thanks!</p>"
    }
  ]
}'
```
**Notes:**
- Make sure curl is installed and properly configured on your system to execute the above command.
- Need to replace 'YOUR_API_KEY' with your actual API key created.

  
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


##### Error Response Attributes

| Attribute | Type | Description |
| --- | --- | --- |
| errors |  array of objects | contain strings: message, field and object: help |
| message |  string | contains error message, if any |
| field |  string | when applicable, contains the specific request parameter identified responsible for the error |
| help |  object | when applicable, contains the helper text to troubleshoot the error |


##### Example JSON Error Responses
The SendGrid API returns standard HTTP status codes and structured error responses in JSON format.
- Mail Send bad response (Error Code : 400)
  ```
  {
    "errors":
    [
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
    "errors":
    [
        {
          "message": "authorization required",
          "field": "null"
        }
    ]
  }
  ```

- Mail send internal server error response (Error Code : 500)
  ```
  {
    "errors":
    [
        {
          "message": "internal server error"
        }
    ]
  }
  ```


[← Back to Home](../README.md)

