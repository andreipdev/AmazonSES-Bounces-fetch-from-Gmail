# ⚠️ Deprecated — Amazon SES Bounces Fetch from Gmail

> **This project is no longer maintained and should not be used in production.**

## What This Was

A PHP script that connected to a Gmail account via IMAP to fetch and parse Amazon SES bounce and complaint notification emails. When Amazon SES encountered a bounced or complained-about email, it would forward a notification to your configured email address. This script would then log into Gmail, find those notification emails, extract the affected email addresses, and optionally delete the processed messages.

## Why It's Outdated

This approach is outdated for two main reasons:

1. **AWS recommends SNS over email forwarding.** While Amazon SES still supports sending bounce/complaint notifications to an email address ("email feedback forwarding"), AWS now **strongly recommends** using [Amazon SNS (Simple Notification Service)](https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity-using-notifications-sns.html) instead. SNS delivers structured JSON notifications that can be processed programmatically via SQS, Lambda, HTTP endpoints, and more — far more reliable and scalable than scraping an email inbox.

2. **Gmail disabled plain-password IMAP access.** In 2022, Google [removed support for "Less Secure Apps"](https://support.google.com/accounts/answer/6010255), meaning you can no longer authenticate to Gmail IMAP with just a username and password (as this script does). You would now need OAuth2 or App Passwords, neither of which this script supports.

## What to Use Instead

Use **Amazon SNS notifications** for bounce and complaint handling. The recommended setup is:

1. Create an SNS topic in AWS.
2. Configure your SES verified identity to publish bounce/complaint notifications to that topic.
3. Subscribe an endpoint (e.g., an AWS Lambda function, SQS queue, or HTTP webhook) to process the notifications.
4. Optionally disable email feedback forwarding to avoid duplicates.

### Useful AWS Documentation

- [Setting up event notifications for Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity-using-notifications.html)
- [Receiving Amazon SES notifications using Amazon SNS](https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity-using-notifications-sns.html)
- [Handling Bounces and Complaints (AWS Blog)](https://aws.amazon.com/blogs/messaging-and-targeting/handling-bounces-and-complaints/)

## Original Usage (for reference)

**Requirements:**
- `php_imap` extension
- IMAP enabled on your Gmail account

```php
<?php
require_once("AmazonSESBounces.php");

$bounces = new AmazonSESBounces();
$bounces->setGmailCredentials('you@gmail.com', 'your-password');
$bounces->setLabel('Amazon Bounces'); // omit if using INBOX
if ($bounces->connect()) {
    $emails = $bounces->getEmailsThatBounced();
    print_r($emails);

    $bounces->deleteEmailsFound();
    $bounces->end();
} else {
    print_r($bounces->getErrors());
}
```
