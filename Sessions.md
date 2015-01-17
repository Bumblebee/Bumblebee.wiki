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

In order to make this reusable in your preferred test framework, you would want to create a base test fixture with this variable as protected.  Any derived classes could then reference this variable.  The example below is for NUnit.

```csharp
[TestFixture]
public abstract class SessionFixture
{
  protected Session Session { get; set; }

  [SetUp]
  public void SetUp()
  {
    Session = new Session<InternetExplorer>();
  }

  [TearDown]
  public void TearDown()
  {
    Session.End();
  }
}

[TestFixture]
public class LoginPageTests : SessionFixture
{
  [Test]
  public void given_invalid_login_when_logging_in_should_display_error()
  {
    Session
      .NavigateTo<LoginPage>("http://someuri.org/login");
  }
}
```

### Thread-Safe Sessions
The framework has a built-in, thread-safe method for establishing a Session that can be used across multiple methods within a test fixture or even across multiple fixtures on one thread without having to first construct it.  

An example is below.

```csharp
[TestFixture]
public class LoginPageTests
{
  [Test]
  public void given_invalid_login_when_logging_in_should_display_error()
  {
    Threaded<Session>
      .With<InternetExplorer>()
      .NavigateTo<LoginPage>("http://someuri.org/login");
  } 

  [TearDown]
  public void TearDown()
  {
    Threaded<Session>
      .End();
  }
}
```

You can keep referencing the same Session in each and every method.  And if you are leveraging a test framework that spins off multiple threads running your tests, you can be assured that each Session is in it's own thread and safe from harm.

In some cases, you will want to use a driver environment that does not have a default public constructor.  In those cases, you can pass in an instance to the With() method.

```csharp
[Test]
public void given_invalid_login_when_logging_in_should_display_error()
{
  Threaded<Session>
    .With(new LocalEnvironment(true))
    .NavigateTo<LoginPage>("http://someuri.org/login");
} 
```

## Sharing Sessions
Usually, during a test, you will want to share a *Session* across multiple methods.  There are a couple of ways of handling this.

### Manual - Variable
You can set up a session and place it into a class-level variable.

```csharp
public Session _session;

[SetUp]
public void SetUp()
{
  _session = new Session<InternetExplorer>();
}

public void Test()
{
  _session.NavigateTo<MyPage>("http://someuri.org");
}

[TearDown]
public void TearDown()
{
  _session.End();
}
```

### Manual - Property
You can also store the session in a property.

```csharp
public Session Session { get; set; }

[SetUp]
public void SetUp()
{
  Session = new Session<InternetExplorer>();
}

public void Test()
{
  Session.NavigateTo<MyPage>("http://someuri.org");
}

[TearDown]
public void TearDown()
{
  Session.End();
}
```

### Built-in, Thread-safe

The framework also has a built-in, thread-safe option for storing your session.  It is called ```Threaded<Session>``` and does not force the user to set up before hand, nor does it require initialization.  The first time it is used, the system constructs the Session object and places it into a ```ThreadLocal<Session>``` variable.  This means that if two instances of this test are run by a performance tool that is trying to simulate the load of multiple users, each test will be in their own thread and will have their own Session instance. 

```csharp
public void Test()
{
  Threaded<Session>
    .With<InternetExplorer>()
    .NavigateTo<MyPage>("http://someuri.org");
}

[TearDown]
public void TearDown()
{
  Threaded<Session>
    .End();
}
```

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