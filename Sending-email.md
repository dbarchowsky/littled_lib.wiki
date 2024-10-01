## Littled Mailer class

Override the `Littled\Utility\Mailer` class to specify the SMTP host and port.

```php
/* This assumes a SMTP class defined with constants holding SMTP server connection properties. */
class MyMailer extends Mailer
{
    public static string $host = SMTP::SMTP_HOST;
    public static ?int $port = SMTP::SMTP_PORT;
}
```

## Sending email

Call `MyMailer::send()` to send an email.

```php
$mail = (new BFHMailer())
    ->setRecipientEmail($recipient_email)
    ->setRecipientName($recipient_name)
    ->setSenderEmail(SMTP::SENDER_ACCOUNT)
    ->setSenderName($sender_name)
    ->setPassword(SMTP::SENDER_PASSWORD)
    ->setSubject($subject)
    ->setBody($body);
$mail->send();
```

## Using remote email services

For example, after signing up with MXRoute, a remote SMTP server address and port are provided. An email account is then created on that service. In the above example, the login information for that account are stored in `SMTP::SENDER_ACCOUNT` and `SMTP::SENDER_PASSWORD`.