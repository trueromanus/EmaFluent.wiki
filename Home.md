# Basics

### Smtp server settings

You may setup settings several ways:

First way is call method **SetSendingSettings ( string connectionString )** in EmaFluent
**connectionString may contains key-value settings (like sql server connectionString)**
- EnableSSL=(true|false) _Enable SSL secure_
- UseDefaultCredentials=(true|false) _Use default credentials (default true)_
- Timeout=(more 0) _Timeout waiting server response_
- Port=(0..65535) _Server port_
- Host=(host address) _IP or domain_
- UserLogin=(login) _User login_
- UserPassword=(password) _User password_

#### Example:

```
.SetSendingSettings ("Host=127.0.0.1;Port=25;UserLogin=test;UserPassword=test")
```

Second way is call method **SetSendingSettings ( Action<IEmailSendingProvider> action )** in EmaFluent

First argument it lambda action within created EmailSendingProvider instance.

#### Example:

```
.SetSendingSettings (
  ( provider ) => provider
    .Host ( "<Smtp host>" )
    .Port ( <Port> )
    .SetNetworkCredential ( "<User login>" , "<User password>" )
  )
```

And last way is call method **SetSendingSettings ( IEmailSendingProvider emailSendingProvider )** in EmaFluent

First argument it instance IEmailSendingProvider already completed.

You may created direct in method argument as well. 

#### Example:
```
.SetSendingSettings ( 
   new EmailSendingProvider()
     .Host ( "<Smtp host>" )
     .Port ( <Port> )
     .SetNetworkCredential ( "<User login>" , "<User password>" )
)
```

### Create email

Minimal required parameters:

- Body
- To address or addresses
- From address
- Subject

Order methods is not important.

#### Example:

```
new DefaultEmaFluent ( new EmaFluentFactory () )  
  .From ( "lolik@mail.pl" )
  .To ( "bolik@mail.pl" )
  .Subject ( "Hi" )
  .Body ( "<Body content in string respresent>" )
```

### Send email

You may call **Send** method synchronize or asynchronized (async/await).

Synchronize it simple:
```
  new DefaultEmaFluent 
  ..
  .Send()
```

Asynchronized version:
```
  await (new DefaultEmaFluent 
  ..
  <...>.Send())
```