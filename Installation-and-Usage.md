# # Installation

**Install the package using NPM:**

```bash
npm install SESEmailSenderV3
```

# # Usage

## Basic Example

Ensure AWS permissions for SES and S3 are configured using either DefaultProvider or explicit AWS credentials.

```javascript
const { sendEmail } = require('AWSSES-email-senderV3');

const awsConfigParams = {
  region: 'us-east-1',
  credentials: {
    accessKeyId: 'your-access-key',
    secretAccessKey: 'your-secret-key',
  },
};

const emailParams = {
  FromEmailAddress: 'sender@example.com',
  ToAddresses: ['recipient@example.com'],
  Subject: 'Test Email',
  BodyTemplate: 'email-template.html',
  BucketName: 'my-email-templates',
  BodyData: { name: 'John Doe' },
};

sendEmail(emailParams, awsConfigParams)
  .then((response) => console.log('Email sent successfully!', response))
  .catch((error) => console.error('Failed to send email:', error));
```

# # Advanced Usage
## `sendEmail(params, awsConfigParams)`

### Parameters
- **`params`**:
  - `FromEmailAddress` (string, required): Sender's email address.
  - `ToAddresses` (array of strings, required): Recipient email addresses.
  - `Subject` (string, required): Email subject.
  - `BucketName` (string, optional): S3 bucket for templates.
  - `BodyTemplate` (string, optional): S3 key for templates.
  - `BodyData` (object, optional): Placeholder data.
  - `AttachmentBucketName` (string, optional): S3 bucket for attachments.
  - `attachmentKeys` (array of strings, optional): Keys for attachments.

- **`awsConfigParams`**:
  - `region` (string, required): AWS region.
  - `credentials` (object, required): AWS credentials.

### Response
- Resolves:
  ```javascript
  { statusCode: 200, message: "Success" }

### Rejects
- Rejects:
   ```javascript
  { statusCode: 400, message: "Error occurred", error: "<Error details>" }