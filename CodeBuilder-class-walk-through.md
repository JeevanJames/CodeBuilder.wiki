This wiki provides a walk-through of the `CodeBuilder` class's core methods with examples. The language provider used for all examples will be `LanguageProvider.CSharp()`.

## `Line` method
The `Line` method adds a single line to the generated code at the current indentation level.
```cs
builder.Line("DateTime dt = DateTime.Now");

// Use interpolated strings or string.Format to format strings
string dateTimeExpr = "DateTime.UtcNow";
builder.Line($"DateTime dt = {dateTimeExpr};");
``` 

If the string passed to `Line` is `null`, the method will no-op.
```cs
// This will do nothing
builder.Line(null);
```

The `Line` method has a second optional `bool` parameter `condition`, which controls whether to actually output the specified string.
```cs
bool useUtc = true;

// Only one of the following lines will be generated, depending on the value of useUtc
builder
    .Line("DateTime dt = DateTime.Now;", !useUtc)
    .Line("DateTime dt = DateTime.UtcNow;", useUtc);
```

The `Line` method has an overload that allows you specify a more dynamic/complex condition using a `Func<bool>` predicate instead of a simple `bool`.
```cs
// Very contrived example: This line is generated only on weekend afternoons.
builder.Line("DateTime dt = DateTime.Now;", () =>
{
    // C# 9 syntax, if you're wondering
    if (DateTime.Now.DayOfWeek is not (DayOfWeek.Saturday or DayOfWeek.Sunday))
        return false;
    if (DateTime.Now.Hour <= 12)
        return false;
    return true;
});
```

## `Inline` method
The `Inline` method starts a block of code that appends to a single line until the `Done` method is called. The `Done` method ends the single line context, outputs the completed line in the builder and moves to the next line.

Inside the `Inline` context, the following fluent methods are available to construct the single line:

### `Add` method
`Add` appends a string to the line, optionally controlled by a `bool` condition or `Func<bool>` predicate (similar to the signature of the `Line` method).
```cs
// If cs8 is true, generates "Customer? customer = null!;"
// If cs8 is false, generates "Customer customer = null;"
bool cs8 = true;
builder.Inline("Customer")
    .Add("?", cs8)
    .Add("customer = null")
    .Add("!", cs8)
    .Add(";");
    .Done();
```

### `Repeat` method
The `Repeat` method is similar to the `Repeat` method on the `CodeBuilder` class, except it can only help construct a single line.
```cs
// This call generates the following line:
// AddUser(firstName, lastName, email, dob, isActive);
string[] parameters = { "firstName", "lastName", "email", "dob", "isActive" };
builder.Inline("AddUser(")             // method call and opening parens
    .Repeat(parameters, (cb, s) => cb
        .Add(s.Item)                   // parameter name
        .Add(", ", !s.IsLast))         // add comma if not the last item
    .Add(");")                         // closing parens and semi-colon
    .Done();
```
