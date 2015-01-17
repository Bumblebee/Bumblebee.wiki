A block is an area on a web page. This could be an entire page, or a subset, like a tab menu, or a sidebar. Each block is represented by a class that extends *Block*. Blocks can contain child elements or child blocks. Each child is represented by a property in the parent block's class. Say we have some home page *HomePage*.

```c#
public class HomePage : Block
{
    public HomePage(Session session) : base(session)
    {
    }

    // Properties go here
}
```

BaseBlock here is a base type that is not provided by Bumblebee, but extends Block. It is the base block for this project. See the section on [block scope](https://github.com/patrickherrmann/Bumblebee/wiki/#block-scope) for an explanation.

[Top](.)
