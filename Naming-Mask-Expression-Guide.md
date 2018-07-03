# Syntax

The naming syntax is very simple. Expressions consist of a variable and zero or more filters in the format `${variable|filter}`. Anything not wrapped in `${}` is included as static text in the output.

### Example
```
With text content:
Input:  <a href="/textbook/circuits">Electrical Fundamentals</a>
Mask:   Book-${text|defVar:file}.${ext|def:pdf}
Output: Book-Electrical Fundamentals.pdf

Without text content:
Input:  <a href="/textbook/circuits"><img src="download.gif></img></a>
Mask:   Book-${text|defVar:file}.${ext|def:pdf}
Output: Book-circuits.pdf
```

# Reference

## Variables

Every expression must begin with a variable.

Variable Name | Description
----|----
${fileext} | The filename with an extension
${file} | The filename without an extension
${ext} | The extension of the file
${alt} | Alt attribute of the DOM element
${title} | Title attribute of the DOM element
${text} | Text content near the DOM element
${width} | Width of embedded image elements
${height} | Height of embedded image elements
${inum} | An auto-incrementing number
${date} | The current date (use with dateFormat filter)


## Filters

Filters are applied to transform variables. Arguments may be passed to filters using colons like so: `${text|limit:20}`.

Filter Name | Arguments | Description
----|----|----
def | defaultValue | Provides defaultValue if input is empty
defVar | variableName | Provides another variable if input is empty
limit | length | Limit input to given length
trim | | Trim whitespace from input
lower | | Lowercase the input
upper | | Uppercase the input
dateFormat | format | Format a date using moment.js format string
