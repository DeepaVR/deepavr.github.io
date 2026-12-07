# SendGrid v3 API Reference
### Overview
The SendGrid v3 REST API is an interface to send bulk emails and ensure your application supports high-volume traffic. The SendGrid API endpoints enables you to integrate your tech stack to send transactional emails, launch marketing campaigns, manage contacts, and monitor email deliverability and performance metrics.

Base URL: `https://api.sendgrid.com`

API Version: REST API v3

### Getting started
To begin using SendGrid, create an account using the free trial option:
1. Navigate to [sendgrid.com](https://sendgrid.com/) and select **Start for free**.
2. Follow the setup wizard to configure your Twilio account, which grants access to SendGrid and other Twilio products.


### Authentication and authorization
The Mail Send API uses standard Twilio SendGrid API keys for authentication and authorization. Users need to create and include the API key as a Bearer token in the Authorization header of the API requests.

### Endpoints
The Mail Send endpoint accepts a JSON payload to configure and send emails. Define core fields (sender, recipient, subject, and content) as well as advanced options like personalizations, attachments, and dynamic templates.
