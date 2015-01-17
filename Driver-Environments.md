A driver environment is responsible for creating a web driver instance based on some context. That context is up to you. Here's an example.

```csharp
public class LocalEnvironment : IDriverEnvironment
{
  public IWebDriver CreateWebDriver()
  {
    return new InternetExplorerDriver();
  }
}

var session = new Session<LocalEnvironment>();
```

I would like to be able to run automations on my own machine, as well as on some remote grid. I'll create an environment implementation for each of these. *LocalEnvironment* generates a basic web driver for running local browser instances. *GridEnvironment* handles the creation of a remote driver. Now I can run my automations in either environment. Because *Session* takes an environment instead of an instance of *IWebDriver*, it is easy to set up parallelization where multiple sessions are running simultaniously.
