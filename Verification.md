When writing automated test cases, you often want to verify that particular condition is true. When it isn't, you want a meaningful exception to be thrown, failing the test case. Using Bumblebee, these verifications are performed using extension methods.

The most versatile form of verification is the `Verify` method. This method can be called at any time during your test case. It's parameter is a predicate; a function that returns true or false. The function you pass to `Verify` takes one parameter, the object that called verify. The function is typically created anonymously with a lambda expression. Here is an example.

```c#
var s = "foo";
s
.Verify(x => x.Length == 3)
.Verify(x => x.EndsWith("o"));
```

The `x` variable is simply our name for the parameter that the predicate accepts. Think of the lambda expression inside of the verification like this:

```c#
public bool LengthIsThree(string x)
{
    return x.Length == 3;
}
```

`Verify` takes whatever object called it and passes it into your function. After performing the verification, it returns the object that called it. This is what allows you to chain verifications together.

### Adding Readability

To make our test cases more readable, we can add a string argument describing what we are verifying, like so:

```c#
var s = "foo";
s
.Verify("that the length is 3", x => x.Length == 3)
.Verify("that the string ends with 'o'", x => x.EndsWith("o"));
```

Adding these strings makes it easy to read through the verifications, and adds a level of self-documentation. In addition, when a verification fails, the failure message will be representative of what happened. Instead of "Unable to verify custom verification", you will get a much more helpful error message, "Unable to verify that the length is 3".