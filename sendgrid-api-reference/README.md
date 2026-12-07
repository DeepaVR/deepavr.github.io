# SendGrid v3 API Reference
### Overview
The SendGrid v3 REST API is an interface to send bulk emails and ensure your application supports high-volume traffic. The SendGrid API endpoints enables you to integrate your tech stack to send transactional emails, launch marketing campaigns, manage contacts, and monitor email deliverability and performance metrics.

Base URL: `https://api.sendgrid.com`

API Version: REST API v3

### Pre-requisites
To begin using SendGrid, create an account using the free trial option:
1. Navigate to [sendgrid.com](https://sendgrid.com/) and select **Start for free**.
2. Follow the setup wizard to configure your Twilio account, which grants access to SendGrid and other Twilio products.
3. Once logged in, from the SendGrid Dashboard expand the **Settings** item in the left sidebar and click the **API Keys** menu item. Click the **Create API Key** button in the API Keys page to generate a new API key. You need to Copy and Save this key else where, as you will never see it again.
4. Next navigate to the menu item **Sender Authentication** under **Settings** itself. Click the **Verify a Single Sender** button to verify the sender email id.


### Authentication and authorization
The Mail Send API uses standard Twilio SendGrid API keys for authentication and authorization. Users need to create and include the API key as a Bearer token in the Authorization header of the API requests.

### Endpoints
The Mail Send endpoint accepts a JSON payload to configure and send emails. Define core fields (sender, recipient, subject, and content) as well as advanced options like personalizations, attachments, and dynamic templates.
