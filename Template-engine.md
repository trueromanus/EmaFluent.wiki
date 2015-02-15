# Template engine

You may use template engines implementing IRenderEngine interface.
Now supported only Razor View Engine (same as in ASP .NET).

Examples for Razor View Engine (for use you need install **EmaFluent.RazorTemplateEngine** nuget package):
```
  var razorEngine = new TemplateEngine(new FileTemplateProvider()) 
      
  DefaultEmaFluent(..)
     .Body<DateTime>(razorEngine,@"c:\test.cshtml",DateTime.Now,isHtml:true)
```

FileTemplateProvider it class allowing **TemplateEngine** have access to file system (to path c:\test.cshtml).
Model have type **DateTime** and value as current date and time **DateTime.Now**. You may used any type.
The result will be the result of rendering a html page in email body.