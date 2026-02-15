# n8n Contact Form to WhatsApp Workflow

This n8n workflow automates the process of sending a WhatsApp notification whenever a contact form is submitted on your website.

## Overview

The workflow consists of:
1.  **Webhook Node**: Listens for `POST` requests from your website's contact form.
2.  **HTTP Request Nodes**: Sends a template message via the WhatsApp Business API (Meta) to specified phone numbers.

## Prerequisites

Before using this workflow, you need:

1.  **n8n Installed**: A self-hosted or cloud version of [n8n](https://n8n.io/).
2.  **Meta for Developers Account**:
    *   A WhatsApp Business Account.
    *   A configured App with WhatsApp product enabled.
    *   A System User Access Token or a temporary access token.
    *   Your `Phone Number ID`.
3.  **WhatsApp Template**:
    *   You must create and get approval for a message template named `lead_form_submitted` in your WhatsApp Manager.
    *   The template should accept 4 variables ({{1}}, {{2}}, {{3}}, {{4}}) corresponding to Name, Phone, Email, and Message.

## Setup Instructions

1.  **Import the Workflow**:
    *   Download `workflow.json` from this repository.
    *   In your n8n dashboard, click **Add Workflow** -> **Import from File**.

2.  **Configure Credentials**:
    *   Open the "WhatsApp message" nodes.
    *   Replace `YOUR_PHONE_NUMBER_ID` in the URL with your actual Phone Number ID.
    *   Replace `YOUR_ACCESS_TOKEN` in the Authorization header with your Meta Access Token.
    *   Replace `RECIPIENT_PHONE_NUMBER` with the phone number you want to receive notifications on (include country code, e.g., `919999999999`).

3.  **Customize the Webhook**:
    *   Open the Webhook node.
    *   Note the URL path (default: `website-form-spotmies`). You can change this to whatever you prefer.
    *   Update your website's contact form to POST data to this webhook URL (Production URL).

## Payload Structure

Your website should send a JSON payload to the webhook looking like this:

```json
{
  "name": "John Doe",
  "phone": "+1234567890",
  "email": "john@example.com",
  "message": "Hello, I am interested in your services."
}
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
