# Markdown Cheatsheet

A quick reference for writing and editing Markdown.

## Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

## Paragraphs and Line Breaks

Separate paragraphs with a blank line.

```markdown
This is the first paragraph.

This is the second paragraph.
```

Add two trailing spaces, or use a `<br>` tag, to force a line break.

```markdown
This line ends with two spaces.  
This line starts on a new line.
```

## Emphasis

| Style | Syntax | Result |
| --- | --- | --- |
| Bold | `**bold**` or `__bold__` | **bold** |
| Italic | `*italic*` or `_italic_` | *italic* |
| Bold and italic | `***both***` | ***both*** |
| Strikethrough | `~~deleted~~` | ~~deleted~~ |
| Inline code | `` `code` `` | `code` |
| Highlight | `<mark>highlight</mark>` | <mark>highlight</mark> |

```markdown
Use **bold** for strong emphasis and *italics* for subtle emphasis.
```

## Lists

### Unordered list

```markdown
- Item
- Item
  - Nested item
  - Another nested item
```

- Item
- Item
  - Nested item
  - Another nested item

### Ordered list

```markdown
1. First
2. Second
3. Third
```

1. First
2. Second
3. Third

### Task list

```markdown
- [x] Completed task
- [ ] Pending task
```

- [x] Completed task
- [ ] Pending task

Use two to four spaces to indent a nested list consistently.

## Links

```markdown
[Link text](https://example.com)
[Link with title](https://example.com "Optional title")
[Relative link](../README.md)

<https://example.com>
<name@example.com>
```

Reference-style links keep repeated destinations readable:

```markdown
[Documentation][docs]

[docs]: https://example.com "Example documentation"
```

Link to a heading within the same document:

```markdown
[Jump to Code](#code)
```

## Images

```markdown
![Alt text](./images/example.png)
![Alt text](./images/example.png "Optional title")
```

HTML provides more control over size and alignment:

```html
<img src="./images/example.png" alt="Alt text" width="300">
```

Always add descriptive alt text for accessibility.

## Blockquotes

```markdown
> A quoted passage.
>
> > A nested quotation.
```

> A quoted passage.
>
> > A nested quotation.

## Horizontal Rules

```markdown
---

***

___
```

## Code

### Inline code

```markdown
Use `git status` to inspect the working tree.
```

Use double backticks to include a single backtick:

```markdown
`` `code with a backtick` ``
```

### Fenced code block

````markdown
```javascript
const greeting = "Hello!";
console.log(greeting);
```
````

Use a language identifier for syntax highlighting.

### Indented code block

```markdown
    const message = "Indented code";
```

## Tables

```markdown
| Name | Type | Notes |
| :--- | :---: | ---: |
| Left | Center | Right |
| Alpha | 10 | One |
```

| Name | Type | Notes |
| :--- | :---: | ---: |
| Left | Center | Right |
| Alpha | 10 | One |

- `:---` left-aligns the column
- `:---:` centers the column
- `---:` right-aligns the column

Escape a pipe in a table cell with `\|`.

## Escaping Characters

Use a backslash to escape Markdown punctuation.

```markdown
\*literal asterisks\*
\# literal heading
\[literal brackets\]
```

Characters that commonly need escaping include:

```text
\ ` * _ { } [ ] ( ) # + - . ! | >
```

## HTML

Most Markdown processors allow inline HTML:

```html
<details>
  <summary>Click to expand</summary>

  Hidden Markdown or HTML content.
</details>

<kbd>Ctrl</kbd> + <kbd>C</kbd>
<sub>subscript</sub>
<sup>superscript</sup>
```

<details>
  <summary>Click to expand</summary>

  Hidden Markdown or HTML content.
</details>

## Footnotes

```markdown
This statement needs a citation.[^1]

[^1]: This is the footnote text.
```

This statement needs a citation.[^1]

[^1]: This is the footnote text.

Footnote support varies by Markdown processor.

## Callouts

Some renderers, such as GitHub and VS Code extensions, support callout-style blockquotes:

```markdown
> [!NOTE]
> Useful context or additional information.

> [!TIP]
> A helpful recommendation.

> [!WARNING]
> A potential issue or action to avoid.
```

> [!NOTE]
> Useful context or additional information.

> [!TIP]
> A helpful recommendation.

> [!WARNING]
> A potential issue or action to avoid.

## Math

Inline and block math are supported by processors that use MathJax or KaTeX.

```markdown
Inline formula: $E = mc^2$

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
```

## Comments

HTML comments are not displayed:

```markdown
<!-- This comment will not be rendered. -->
```

## Recommended Editing Practices

- Use hyphen bullets for consistent rendering.
- Keep heading levels logical: one `H1` per document, then nested `H2` and `H3` headings.
- Leave a blank line around headings, lists, blockquotes, tables, and code blocks.
- Add a descriptive link title or image alt text.
- Prefer relative paths for files within the repository.
- Keep table lines simple and leave alignment spaces for readability.
- Wrap prose manually only when the repository style requires it.
- Preview the document because Markdown flavors differ.
- Check that code fences use the same backtick or tilde delimiter and close properly.

## VS Code Markdown Shortcuts

| Action | Windows |
| --- | --- |
| Toggle bold | `Ctrl+B` |
| Toggle italic | `Ctrl+I` |
| Open Markdown preview | `Ctrl+Shift+V` |
| Open preview beside document | `Ctrl+K`, then `V` |
| Toggle a line or selection as a comment | `Ctrl+/` |
| Format document | `Shift+Alt+F` |
| Multi-cursor selection | `Alt+Click` |