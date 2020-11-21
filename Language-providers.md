NCodeBuilder provides a concept of language providers that provide language-specific enhancements to the framework. Currently, language providers provide the following enhancements to the framework:

* __Comments__: Language providers can specify how single-line, multi-line and documentation comments are output for their underlying language. These are used by the `CodeBuilder` class' `Comment`, `MultiLineComment` and `DocComment` methods to correctly output these types of comments.
* __Code Blocks__: Language providers can specify how to output code blocks specific to their underlying language. These are used by the `CodeBuilder` class' `Block` and `EndBlock` methods.
* __Default Indentation__: Language providers can specify the default indentation size for their underlying language.

The `CodeBuilder` class constructor accepts an optional `LanguageProvider` parameter. If not specified, then it defaults to an invariant provider `LanguageProvider.NoLanguage` that provides no-op implementations for comments and code blocks.
```cs
var builder = new CodeBuilder();
// is the same as:
var builder = new CodeBuilder(LanguageProvider.NoLanguage);
```

## Additional language provider settings
Language providers can have additional settings specific to the language they support. For example, the C# language provider (`CSharpLanguageProvider`) has a property called `BraceStyle` that allows you to configure how opening braces of code blocks are formatted.
```cs
var csharp = new CSharpLanguageProvider { BraceStyle = CLanguageBraceStyle.SameLine };
var builder = new CodeBuilder(csharp);
```

## Implementing a custom language provider
The `LanguageProvider` class has the following properties that need to be assigned. Some properties have defaults, so if you're happy with them, you don't need to assign the property.

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `IndentSize` | `int` | The size in characters of a single indentation. | 0 |
| `CommentBuilder` | `Action<CodeBuilder, CodeLine>` | A delegate that outputs a single-line comment. | None. This needs to be implemented |
| `MultiLineCommentBuilder` | `Action<CodeBuilder, IEnumerable<CodeLine>>` | A delegate that outputs a multi-line comment. | Outputs multiple single-line comments. |
| `DocumentationCommentBuilder` | `Action<CodeBuilder, IEnumerable<CodeLine>>` | A delegate that outputs a documentation comment. | Outputs a multi-line comment. |
| `StartBlockBuilder` | `Action<CodeBuilder, string?>` | A delegate that outputs the start of a new code block. | Indents one level. |
| `EndBlockBuilder` | `Action<CodeBuilder>` | A delegate that outputs the end of a code block. | Unindents one level. |

For one-off language providers, you can just create an instance of `LanguageProvider` and assign the appropriate properties. For example, the following example is a language provider for Markdown:
```cs
var markdown = new LanguageProvider("Markdown")
{
    IndentSize = 4,
    CommentBuilder = (cb, comment) => cb.Line($"<!-- {comment} -->"),
    MultiLineCommentBuilder = (cb, comments) => cb
        .Line("<!--")
        .Repeat(comments, (cb2, comment) => cb2.Line($"    {comment}")
        .Line("-->"),
    StartBlockBuilder = (cb, line) => _ = cb.Indent,
    EndBlockBuilder = cb => _ = cb.Unindent,
};
```

For reusable language providers or if you want to add extra options for the language, derive a new class from the `LanguageProvider` class and set the defaults in its constructor:
```cs
public sealed class MarkdownProvider : LanguageProvider
{
    public MarkdownProvider() : base("Markdown")
    {
        IndentSize = 4;
        CommentBuilder = (cb, comment) => cb.Line($"<!-- {comment} -->");
        MultiLineCommentBuilder = (cb, comments) => cb
            .Line("<!--")
            .Repeat(comments, (cb2, comment) => cb2.Line($"    {comment}")
            .Line("-->");
        StartBlockBuilder = (cb, line) => _ = cb.Indent;
        EndBlockBuilder = cb => _ = cb.Unindent;
    }
}
```
