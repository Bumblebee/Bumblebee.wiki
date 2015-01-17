Before we can use our page/block objects, we need to set up a browser [*Session*](../blob/master/Bumblebee/Setup/Session.cs). To construct one, you will need to provide a driver environment, which is any class that implements the [*IDriverEnvironment*](../blob/master/Bumblebee/Setup/IDriverEnvironment.cs) interface.  You can learn more about driver environments [here](./Driver-Environments).

For the example below, we are using a built-in environment called [*InternetExplorer*](../blob/master/Bumblebee/Setup/DriverEnvironments/InternetExplorer.cs).

```csharp
var environment = new InternetExplorer();
var session = new Session(environment);
```

You can also assemble Sessions with one line, as long as the IDriverEnvironment you have chosen to use has a default constructor.

```csharp
var session = new Session<InternetExplorer>();
```

I would like to be able to run automations on my own machine, as well as on some remote grid. I'll create an environment implementation for each of these. *LocalEnvironment* generates a basic web driver for running local browser instances. *GridEnvironment* handles the creation of a remote driver. Now I can run my automations in either environment. Because *Session* takes an environment instead of an instance of *IWebDriver*, it is easy to set up parallelization where multiple sessions are running simultaniously.

### Automations

Now that our *Session* is set up and instantiated, we can run this automation:

```c#
Session.NavigateTo<HomePage>(url)
    .FavoriteColorSelectBox.Options.Random().Click()
    .AboutLink.Click();
```

or these:

```c#
Session.NavigateTo<HomePage>(url)
    .UsernameField.EnterText("randylahey@sunnyvale.org")
    .PasswordField.EnterText("password1234")
    .LogInButton.Click<ProfilePage>();
```

```c#
Session.NavigateTo<HomePage>(url)
    .UsernameField.EnterText("invalid")
    .PasswordField.EnterText("invalid")
    .LogInButton.Click<HomePage>()
    .VerifyPresence(By.Id("invalidLoginMessage"));
```

The testcases are fairly readable, even if how they work is dubious. Notice that clicking the log in button requires a generic type parameter. In the context of the test case this snippet automates, we now know where it will (or *should*) end up, so we specify here.

As you can see, I usually put each subject and action on its own line, for readability. Entering a dot at the beginning of a line will trigger Intellisense to show you the properties available in the current block. If we were to continue the first test case, the next line would present properties of the *AboutPage* class, since that's what was returned by `.AboutLink.Click()`.

The selection of the random option from the first example deserves some discussion.