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

Every expression must begin with a variable. Some variables can take a parameter like: `${date[YYYY-MM-DD]}`.

Variable Name | Parameter | Description | Example
----|----|----|----
${fileext} | | The filename with an extension |
${file} | | The filename without an extension |
${ext} | | The extension of the file |
${tag} | | Tag name of the DOM element |
${id} | | ID attribute of the DOM element |
${name} | | Name attribute of the DOM element |
${alt} | | Alt attribute of the DOM element |
${title} | | Title attribute of the DOM element |
${text} | | Text content near the DOM element |
${width} | | Width of embedded image elements |
${height} | | Height of embedded image elements
${itemUrl[part]} | See URL parts below | Get parts of the URL for the item. | `${itemUrl[hostname]}`
${frameUrl[part]} | See URL parts below | Get parts of the URL for the frame in which the item was found. | `${frameUrl[hostname]}`
${tabUrl[part]} | See URL parts below | Get parts of the URL for the tab in which the item was found. | `${tabUrl[hostname]}`
${tabTitle} | | Title of the document in the tab |
${frameTitle} | | Title of the document in the frame |
${inum} | | An auto-incrementing number |
${date[format]} | [A moment.js date format](https://momentjs.com/docs/#/displaying/) | The current date | `${date[YYYY-MM]}`

#### URL Parts

The URL parts are the properties of the [URL interface](https://developer.mozilla.org/en-US/docs/Web/API/URL). The following URL parts can be extracted: hash, host, hostname, href, origin, password, pathname, port, protocol, search
, and username. Additionally, individual query parameters may be accessed using search.queryParam. For example: `${itemUrl[search.page]}` would return the `?page=` parameter from the URL.

## Filters

Filters are applied to transform variables. Arguments may be passed to filters using colons like so: `${text|limit:20}`. Regular expression arguments are enclosed in forward slashes and the replacement can use references, for example: `{$text|replace:/abc([0-9]+)/:def$1}`.

Filter Name | Arguments | Description | Example
----|----|----|----
def | defaultValue | Provides defaultValue if input is empty | `${ext\|def:pdf}`
defVar | variableName | Provides another variable if input is empty | `${text\|defVar:file}`
limit | length | Limit input to given length |
trim | | Trim whitespace from input |
lower | | Lowercase the input |
upper | | Uppercase the input |
split | needle, index | Split the input by string or regex and returns the part at index | `${text\|split:,:2}`
replace | needle, replacement | Replace part of the input using string or regex. | `${text\|replace:/abc?/:def}`
noFolder | input | Removes all forward slashes from input
