Bumblebee
=========
In this page:
*   [Overview](https://github.com/patrickherrmann/Bumblebee/wiki#overview)
*   [Blocks](https://github.com/patrickherrmann/Bumblebee/wiki#blocks)
*   [Elements](https://github.com/patrickherrmann/Bumblebee/wiki#elements)
*   [Using Page Objects](https://github.com/patrickherrmann/Bumblebee/wiki#using-page-objects)
*   [Using Linq](https://github.com/patrickherrmann/Bumblebee/wiki#using-linq)
*   [Block Scope](https://github.com/patrickherrmann/Bumblebee/wiki#block-scope)
*   [Specific Blocks](https://github.com/patrickherrmann/Bumblebee/wiki#specific-blocks)
*   [Conveniences](https://github.com/patrickherrmann/Bumblebee/wiki#conveniences)

Overview
--------

Bumblebee is a .NET layer on top of the Selenium browser automation framework. It and the accompanying design pattern allow for standardized creation of page objects, even for dynamic web pages.

Like other page object models, Bumblebee divides testing into two parts. The page objects model the subject of the testing, and the automation uses the page objects to tell the browser what to do.

Bumblebee standardizes the design of page objects and makes the automation scripting trivial. Develop page objects quickly by modeling which parts of the page can be interacted with. Then in the automation, use Intellisense to browse through the available options and build a script.

The basic idea behind Bumblebee is to break each page down into blocks and elements. Use the classes provided by Bumblebee to model your site into page objects. Consume page objects by writing your automation code. If page objects are well designed, writing the automation code should take no effort at all.

[Top](https://github.com/patrickherrmann/Bumblebee/wiki)

Blocks
------

A block is an area on a web page. This could be an entire page, or a subset, like a tab menu, or a sidebar. Each block is represented by a class that extends *Block*. Blocks can contain child elements or child blocks. Each child is represented by a property in the parent block's class. Say we have some home page *HomePage*.

```c#
public class HomePage : BaseBlock
{
    public HomePage(Session session) : base(session)
    {
    }
    
    // Properties go here
}
```

BaseBlock here is a base type that is not provided by Bumblebee, but extends Block. It is the base block for this project. See the section on [block scope](https://github.com/patrickherrmann/Bumblebee/wiki/#block-scope) for an explanation.

[Top](https://github.com/patrickherrmann/Bumblebee/wiki)

Elements
--------

An element is a user interface item. Examples include links, buttons, checkboxes, select boxes, etc. Each type of element is represented by an interface. For example IClickable represents both buttons and links (with a single method, "Click").

Each element on a page gets represented by a property. The most important part of the property is the return type. The type returned should be the interface of the element, for example *ISelectBox*. This is how the user (the person writing the automation test case) can interact with the element. 

### The Interface

The generic type parameter of the return type is where the scope returns to after the element is interacted with. For elements that generally do not change the page, the generic type is typically the type of the parent block (the block of which the element is a property). Suppose there is a select box on our home page for the user to choose their favorite color. We define the property like this:

```c#
public ISelectBox<HomePage> FavoriteColorSelectBox { ... }
```

For elements that generally do change the state of the page, the type parameter is the type of the block that is led to. For example, say we have a link to an about page *AboutPage*.

```c#
public IClickable<AboutPage> AboutLink { ... }
```

Sometimes, however, performing an action could lead to several different places on the site. For example, say we have a "Log In" button. Clicking this button could lead to the profile page *ProfilePage* or stay on the home page with an invalid login message. For elements like this there is no default block where we end up, so we'd like the user to specify where they think it should end up in the context of the automation. To do so, we just leave off the generic type parameter:

```c#
public IClickable LogInButton { ... }
```

Notice there is no generic type parameter after *IClickable*; we don't know where it will go so we don't specify ahead of time.

If there's a link on a page that leads to the same block 99% of the time, but leads somewhere else in rare cases (for example an error popup or a log in page for privileged links), you should still return an *Clickable* leading to the most common return case. In your test case you can still override the default return type by specifying a generic parameter. In other words, giving your interface a generic type sets a default and allows the automator to leave it off.

### The Implementation

To implement the property, we must return a concrete type. For most cases, each interface's corresponding implementation should suffice (Use *Clickable* for *IClickable*). We diverge from this pattern when a site contains custom UI elements (like jQuery select boxes and such). If the element on the page fits the interface, but is implemented differently, make a custom implementation and use that.

Element implementations take two parameters. The first is the parent block of the element, which it uses for scope. Just pass *this*, as we are calling from the parent block. The second is the selector for the element (a Selenium *By* object). Alternatively, you can pass the *IWebElement* representing the element, which is often useful.

Here are the properties above implemented fully:

```c#
public ISelectBox<HomePage> FavoriteColorSelectBox
{
    get { return new SelectBox<HomePage>(this, By.Id("favoriteColor")); }
}

public IClickable<AboutPage> AboutLink
{
    get { return new Clickable<AboutPage>(this, By.Id("aboutLink")); }
}

public IClickable LogInButton
{
    get { return new Clickable(this, By.Id("logInButton")); }
}
```

and in the context of our *HomePage* class with some login elements added:

```c#
public class HomePage : Page
{
    public HomePage(Session session) : base(session)
    {
    }
    
    public ISelectBox<HomePage> FavoriteColorSelectBox
    {
        get { return new SelectBox<HomePage>(this, By.Id("favoriteColor")); }
    }

    public IClickable<AboutPage> AboutLink
    {
        get { return new Clickable<AboutPage>(this, By.Id("aboutLink")); }
    }

    public IClickable LogInButton
    {
        get { return new Clickable(this, By.Id("logInButton")); }
    }
    
    public ITextField<HomePage> UsernameField
    {
        get { return new TextField<HomePage>(this, By.Id("usernameField")); }
    }
    
    public ITextField<HomePage> PasswordField
    {
        get { return new TextField<HomePage>(this, By.Id("passwordField")); }
    }
}
```

Great! Now what does this buy us?

[Top](https://github.com/patrickherrmann/Bumblebee/wiki)

Using Page Objects
------------------

### Session

Before we can use our page objects, we need to set up our *Session* object. Think of *Session* as a browser instance. To construct one, we need to pass an IDriverEnvironment. A driver environment is responsible for creating a web driver instance based on some context. That context is up to you. Here's an example.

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

[Top](https://github.com/patrickherrmann/Bumblebee/wiki)

Using Linq
----------

The *Options* property in the first example above returns an *IEnumerable* of options. This allows the automator to decide which option to act on however they like. Using linq we get many methods for free. Here are some examples of valid selections:

```c#
Options.First().Click();
```
Clicks the first option.

```c#
Options.Last().Click();
```
Clicks the last option.

```c#
Options.ElementAt(3).Click();
```
Clicks the fourth option.

```c#
Options.WithText("Green").Single().Click();
```
Clicks the option with text "Green". Throws an exception if there aren't any or if there are more than one.

```c#
Options.WithText("Green").First().Click();
```
Clicks the *first* option with text "Green". Throws an exception if there aren't any, but not if there are multiple.

```c#
Options.Skip(1).Random().Click();
```
Clicks any but the first option at random.

```c#
Options.Reverse().Skip(1).Random().Click();
```
Clicks any but the last option at random.

```c#
Options.Where(opt => opt.Text.EndsWith("e")).First().Click();
```
Clicks the first options whose text ends with "e".

```c#
Options.Unselected().Random().Click();
```
Click a random option excluding the one already selected.

Note that *Random*, *WithText*, and *Unselected* are not part of linq, but come with Bumblebee.

We can use this pattern whenever we have a collection of similar elements. Suppose we have a user search page on our site. The search results come back as a list of user profile links. We can easily model all of these links with a single property:

```c#
public IEnumerable<IClickable<ProfilePage>> ProfileLinks
{
    get
    {
        return GetElements(By.ClassName("profileLink")).Select(link => new Clickable<ProfilePage>(this, link));
    }
}
```

Now in our automations we can type

```c#
ProfileLinks.First().Click();
```

along with all the other selectors.

[Top](https://github.com/patrickherrmann/Bumblebee/wiki)

Block Scope
-----------
Each block is associated with an HTML tag (an element in the DOM). All selectors within the block search within the block by searching only within its corresponding tag. By default, the scope of a block is that of its parent class. To narrow the scope of the block, set the *Tag* property in the constructor of the block. For example, say the user search mechanism is on several different pages, but is always wrapped in a *div* with class "userSearch". We should create a block to represent it.

```c#
public class UserSearchBox : Block
{
    public UserSearchBox(Session session) : base(session)
    {
        Tag = GetElement(By.ClassName("userSearch"));
    }
    
    public ITextField<UserSearchBox> UsernameField
    {
        get { return new TextField<UserSearchBox>(this, By.Id("userSearchField")); }
    }
    
    public IClickable<UserSearchResultsBox> SearchButton
    {
        get { return new Clickable<UserSearchResultsBox>(this, By.Id("userSearchButton")); }
    }
}
```

In the constructor, the scope is set to only search within the *div* in question. Because each constructor calls its base constructor first, scope narrowing cascades down from the base block. This raises the question, what is the default *Tag* selected from Block? *There actually isn't one*. There should only be one class that directly extends Block, which is to be used as your base block from then on. Lets create one.

```c#
public class BaseBlock : Block
{
    public BaseBlock(Session session) : base(session)
    {
        Tag = Session.Driver.GetElement(By.TagName("body"));
    }
}
```

This class will serve as the base for all of our blocks. We set the initial scope to be inside the body of the page here, but you can make it whatever you want. Notice we cannot use *GetElement*; *GetElement* searches within the current scope, which is not yet defined (we are currently defining it). Now we change our *UserSearchBox* class to extend the right block.

```c#
public class UserSearchBox : BaseBlock
{
    public UserSearchBox(Session session) : base(session)
    {
        Tag = GetElement(By.ClassName("userSearch"));
    }
    
    public ITextField<UserSearchBox> UsernameField
    {
        get { return new TextField<UserSearchBox>(this, By.Id("userSearchField")); }
    }
    
    public IClickable<UserSearchResultsBox> SearchButton
    {
        get { return new Clickable<UserSearchResultsBox>(this, By.Id("userSearchButton")); }
    }
}
```

The *GetElement* call in the constructor searches within the current scope, which is the body of the page, as specified in the base block. The `By.Id("userSearchField")` selector in the *UsernameField* property will search within the current scope, an element with class "userSearch". Limited selectors to a scope often makes for simpler selectors.

Suppose there is a user search box on the home page. We can add one like so:

```c#
public class HomePage : BaseBlock
{
    public HomePage(Session session) : base(session)
    {
    }
    
    public UserSearchBox UserSearchBox
    {
        get { return new UserSearchBox(Session); }
    }
    
    ...
}
```

After we add the ProfileLinks property to a block called *UserSearchResultsBox*, we can do this:

```c#
Session.NavigateTo<HomePage>(url)
    .UserSearchBox
    .UsernameField.EnterText("Corey Trevor")
    .SearchButton.Click()
    .ProfileLinks.First().Click();
```

[Top](https://github.com/patrickherrmann/Bumblebee/wiki)

Specific Blocks
---------------

Child blocks are cool, and so is using linq to play with lists of elements. There's no reason we can't play with lists of blocks! Here's an example where we might do that.

Suppose our webpage has a table. Each row of the table represents some user, and has three things (bear with me):
*    A link to the user's profile
*    A check box indicating whether or not they are active
*    A select box indicating their favorite color

We would like to be able to interact with any of these elements from our automation.

This block is different from any of the other blocks we've discussed thus far. There can be multiple instances on a page, so to distinguish we must pass it the web element we're talking about. For this type of block we use *SpecificBlock*. If I were to ask you for an instance of a block, and you had to ask "which one?", then that block should be modeled by a *SpecificBlock*.

```c#
public class UserTableRow : SpecificBlock
{
    public UserTableRow(Session session, IWebElement tag) : base(session, tag)
    {
    }

    public IClickable<ProfilePage> ProfileLink
    {
        get { return new Clickable<ProfilePage>(this, By.ClassName("profileLink")); }
    }
    
    public ICheckbox<UserTableRow> ActiveCheckbox
    {
        get { return new Checkbox<UserTableRow>(this, By.ClassName("activeCheckbox")); }
    }

    public ISelectBox<UserTableRow> FavoriteColorSelectBox
    {
        get { return new SelectBox<UserTableRow>(this, By.ClassName("favoriteColorSelect")); }
    }
}
```

Now we can set up the list of blocks.

```c#
public IEnumerable<UserTableRow> UserTableRows
{
    get 
    {
        return GetElements(By.CssSelector(".userTable tr"))
            .Select(tr => new UserTableRow(Session, tr));
    }
}
```

Lets say for simplicity that this table is on the home page. Now we can write a test case like this:

```c#
Session.NavigateTo<HomePage>(url)
    .UserTableRows.First()
    .ActiveCheckbox.Check()
    .FavoriteColorSelectBox.Options.Random().Click()
    .ProfileLink.Click();
```

This gives the automation script the power to interact with anything on the page, using very little code.

Because specific blocks require an element to clarify which block you're talking about, specific blocks cannot be the target of elements (you should never write `IClickable<UserTableRow>` because it wouldn't know which row to give you or how). The exception is from inside the specific block itself (inside *UserTableRow* we have `ISelectBox<UserTableRow>`), in which case Bumblebee understands that the only element you could logically be referring to is the parent one (itself).

[Top](https://github.com/patrickherrmann/Bumblebee/wiki)

Conveniences
------------
### Pause

Call *Pause(int miliseconds)* at any point in your automation and execution will pause. Scope will be returned exactly where it was.

### Hover

To hover over any element, call *Hover(int miliseconds)* to hover the mouse over that element for the specified number of seconds. Like when pausing, scope will be returned to exactly where it was.

### Get the Current Block

To continue an automation without continuing one long expression, use *Session.CurrentBlock* and pass the type of the page you're on. This is especially useful when setting up test cases. A suite of tests might start out the same; they go to the site and log in. Then the individual test cases can pick up from there with `Session.CurrentBlock<LoggedInPage>...`.

Similarly, if you want to switch focus to a different block you can do it inline with `ScopeTo<SomePage>`.

### Verification

Perform verifications from within your automation expression. Scope returns to where it was before the call. There are specific verification methods for verifying the presence or absence of an element, verifying the text of an element, and verifying the selected/unselected status of an option. For a greater degree of flexibility, you can call *Verify* at any point in your test case, and give a predicate to verify in the form of a lambda expression. The parameter of the lambda expression is the calling object. The example below verifies that a select box has five options and then clicks the last.

```c#
...
.SomeSelectBox.Options
.Verify(opts => opts.Count() == 5)
.Last().Click()
...
```

[More information about verification](https://github.com/patrickherrmann/Bumblebee/wiki/Verification)

### Drag and Drop

Selenium supports dragging elements onto other elements, as well as dragging elements by a certain offset. Lets say we have a web page which has a visual calendar in which appointments can be dragged from one time to another. Lets say the page object, `AppointmentCalendarPage`, has properties `Appointments` and `TimeSlots`, which each return `IEnumerable<IClickable<AppointmentCalendarPage>>` so that the appointments and time slots can be filtered through using LINQ. The following automation drags the first appointment into the last time slot, and then drags the last appointment up 50 pixels. The second drag anticipates an alert dialog, and dismisses it.

```c#
...
.AppointmentCalendarPage
.Drag(acp => acp.Appointments.First()).AndDrop(acp => acp.TimeSlots.Last())
.Drag(acp => acp.Appointments.Last()).AndDrop<AlertDialog>(0, -50)
.Dismiss<AppointmentCalendarPage>();
```

### Debug printing

Debug by printing information within automations. Call *DebugPrint* to print the current object, or pass a function to operate on the object first. The example below clicks the last option of a select box, but first prints the first option's text.

```c#
...
.SomeSelectBox.Options
.DebugPrint(opts => opts.First().Text)
.Last().Click()
...
```

If your lambda returns an `IEnumerable` of some kind, `DebugPrint` will print each value. For example, you can instead print all of the select box options like so:

```c#
...
.SomeSelectBox.Options
.DebugPrint(opts => opts.Select(opt => opt.Text))
.Last().Click()
...
```

### Frames

Frames are easy! They are just blocks. Other blocks can extend them, which causes the frame to be selected before the child block's constructor is even executed. Is the whole site content in a frame? Select the frame in your base block and forget about it. 

After selecting a frame in the constructor in a frame block, don't forgot to set the the *Tag* element. Any old elements you had selected will be stale after switching frames. Throw in a `Tag = Session.Driver.GetElement(By.TagName("body"));` and you should be all set to continue nesting blocks.

### Alerts

Ordinarily if an alert appears you will wind up with an error indicating that you were blocked by a modal dialog. Sometimes, however, you expect an alert to appear during your automation and you'd like to deal with it. For these situations there is a block that represents alerts. 

Say we have a link that deletes a user's profile. Clicking it brings up an alert prompting whether or not you are sure. Canceling stays on the profile page, and accepting goes to the home page. We should set up the link as an `IClickable<IAlertDialog>`. Here are some possible automations:

```c#
...
.DeleteProfileLink.Click()
.Accept<HomePage>()
...
```

```c#
...
.DeleteProfileLink.Click()
.Dismiss<ProfilePage>()
...
```

Alerts can sometimes appear due to very convoluted conditions. In your automation, if you expect an alert to appear, you can call `Click<AlertDialog>()`. *AlertDialog* is Bumblebee's *IAlertDialog* implementation representing popup alerts. If your site uses custom alerts, like lightboxes, make a block that implements *IAlertDialog* and use that instead.

### Storing temporary data

Often during a test it is necessary to verify that two things match. For example, say you change the user's favorite color by randomly selecting a different option in their favorite color select box. Then you view the home page and you want to confirm that it lists their new favorite color. To do this, we need to store the text of the randomly selected option until it's time to verify it. For this we use the *Store* extension method. 

Here's the code first:

```c#
string newFavoriteColor;

Session.NavigateTo<HomePage>(url)
    .UsernameField.EnterText("randylahey@sunnyvale.org")
    .PasswordField.EnterText("password1234")
    .LogInButton.Click<ProfilePage>()
    .FavoriteColorSelectBox.Options.Random()
    .Store(out newFavoriteColor, opt => opt.Text)
    .Click()
    .HomePageLink.Click()
    .FavoriteColorText.VerifyText(newFavoriteColor);
```

First we create a variable in which to store our temporary data, *newFavoriteColor*. When we select our random option, before we click it, we can call *Store* to store information about it. Store takes our variable as an out parameter, which allows the extension method to assign to it. The second parameter is a function acting on the calling object, which in this case is the random option. We return the option's text for storage into the variable. 

On the home page, the *FavoriteColorText* property refers to some dynamic text on the home page. When text is useful for testing, but not interactive, we can use the *ICopy* interface, as done here. We call *VerifyText* on our copy and pass it our variable.

If you need to compare two stored values, use *VerifyEquality* or *VerifyInequality* which take any two objects.

### Playing Sound

This last one started off as a joke, but the more I thought about the better the idea seemed. If you've written many automated tests before, you'll understand the following situation. 

You run an automation with the goal of observing or debugging a certain procedure. You wait twenty or thirty seconds while the test case is doing its thing. You space out for not five seconds. You look back at the screen and the test is over; you missed the part you actually wanted to see. You rerun the test and repeat the whole process again, getting more and more frustrated with yourself.

Bumblebee's "solution" is rather ridiculous: play a "dinging" sound right before the part you care about. When debugging, place `PlaySound()` right before the interesting part of your test and Bumblebee will play a system sound. You can optionally pass it a number of seconds to pause, to give you time to switch to the window or what have you.

### Internal Login Access

Occasionally we need to test features that are specific to a MINDBODY staff login. Rather than require the test runner to insert their Admin credentials before running those tests, we now have a generic user account that we can use. **Username:** autobottech **Password:** autort1234