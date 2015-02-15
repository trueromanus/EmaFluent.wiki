# Fluent approach

You may use fluent approach any way you need.

### Two or more methods

```
  public IEmaFluent CreateBasicSettings(){
     return new DefaultEmaFluent()
           .SetSendingSettings (
 		( provider ) => provider
			 .Host ( "you smtp host" )
 			.Port ( 25 )
			.SetNetworkCredential ( "you smtp login" , "you smtp password" )
	       )
	    .From ( "you from address" );
  }
  ...
  public void SendEmail(string body,string to){
      CreateBasicSettings()
          .To(to),
          .Body(body)
          .Send();
  }
```

### Are several ways to add an multiple address

```
  private IEmaFluent m_EmaFluent;
  ..
  public void AddAddress ( string address ){
     if (address != "test@test.com"){
       m_EmaFluent.To(address);
     }
  }
  ..
  public void SendEmail(){
    AddAddress("test1@test.com");
    AddAddress("test@test.com");
    AddAddress("test2@test.com");
    m_EmaFluent
      .From("from address")
      .Send();
  }
```

Email will been send on **test1@test.com** and **test2@test.com**.