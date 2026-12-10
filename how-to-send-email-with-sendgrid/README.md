[← Back to Home](../README.md)


# How to Send an Email via SendGrid API using Postman

### Objective
This guide shows you how to send a transactional email through the SendGrid v3 API using Postman.

Product

### Prerequisites
To begin using SendGrid, create an account using the free trial option:
1. Navigate to [sendgrid.com](https://sendgrid.com/) and select **Start for free**.
2. Follow the setup wizard to configure your Twilio account, which grants access to SendGrid and other Twilio products.
3. Once logged in, from the SendGrid Dashboard expand the **Settings** item in the left sidebar and click the **API Keys** menu item. Click the **Create API Key** button in the API Keys page to generate a new API key. You need to Copy and Save this key else where, as you will never see it again.
4. Next navigate to the menu item **Sender Authentication** under **Settings** itself. Click the **Verify a Single Sender** button to verify the sender email id.

### Authentication
The SendGrid API uses standard Twilio SendGrid API keys for authentication and authorization. Include the API key created in Pre-requisites steps above, as a Bearer token in the Authorization header of the API requests.
All requests use a Bearer token. Set the `bearerToken` variable in the **SendGrid** environment to your API key, then send it as:
  `Authorization: Bearer {{bearerToken}}`

  ## Getting started in Postman
  1. Select the **SendGrid** environment.
  2. Add your API key to `bearerToken`.
  3. Open a request in this collection and click **Send**.


  ## Common responses
  | Status | Meaning |
  |---|---|
  | 200 / 202 | Success / accepted |
  | 400 | Invalid request body or parameters |
  | 401 | Missing or invalid API key |
  | 403 | API key lacks the required permission |
  | 429 | Rate limit exceeded |


[← Back to Home](../README.md)
