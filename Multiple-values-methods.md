# Multiple values methods

### Summary

Some methods allow pass multiple values:

- To
- Bcc
- Cc
- ReplyTo

You may any sequence implementation **IEnumerable<string>** (arrays, generic collections etc).

#### Examples:

```
  var addresses = new string[] { "first@address.com" , "second@address.com" };
  new DefaultEmaFluent(new EmaFluentFactory ())
    .To(addresses);
```

```
  var addresses = new List<string> { "first@address.com" , "second@address.com" };
  new DefaultEmaFluent(new EmaFluentFactory ())
    .To(addresses);
```