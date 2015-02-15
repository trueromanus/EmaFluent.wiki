# Direct access

### Mail message

You may get instance **MailMessage** in any time. Just call method **GetMailMessage()**.
It may need if in your existing code used **MailMessage** directly.

#### Example:

```
  var mailMessage = new DefaultEmaFluent 
        .. <- here you setup mail in declarative style
    .GetMailMessage();
  
    //use mailMessage in your existing code
    var smtpClient = GetSmtpClient();
    smtpClient.Send(mailMessage);
```

### Smtp client

You may get instance **SmtpClient**. It works in case if you create instance **EmailSendingProvider** directly or if you use closure in lambda within method **SetSendingSettings ( Action<IEmailSendingProvider> action )**. Call method **GetSmtpClient()**.

Example create instance directly

```
  var smtpClient = new EmailSendingProvider ()
    .. <- here you setup smtp settings in declarative style
    .GetSmtpClient();

   //use smtpClient in existing code
```

Example use closure in lambda

```
  SmtpClient smtpClient = null;

  new DefaultEmaFluent
    ..
    .SetSendingSettings ( 
      (emailSettings) => {
           .. <- here you setup emailSettings
           smtpClient = emailSettings.GetSmtpClient();//save setup completed *SmtpClient* instance
      }
```