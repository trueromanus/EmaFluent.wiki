# Dispose

You need always dispose EmaFluent class. You need call mathod **Dispose()** after **Send()/SendAsync()** method or in other moment after sending email.

```
  DefaultEmaFluent(..)
  ...
  .Send()
  .Dispose()
```

```
    var emaFluent = DefaultEmaFluent(..)
    ...
    .Send();

     //you logic

     emaFluent.Dispose();
```