

# Underscore Strings

A lightweight JavaScript library that enhances the Underscore.js `(_)` object with a series of useful string manipulation methods, originally extracted from Prototype.js's String module.

## Installation

Include `underscore-strings.js` **after** loading Underscore.js, as it mixes its methods directly into the `_$` object.

**Browser**
```html
<script src="vendor/underscore.js"></script>
<script src="src/underscore.strings.js"></script>
```

**Component**
```bash
component install aganov/underscore-strings
```

**Manual**
Download the latest source from the [GitHub releases](http://github.com/aganov/underscore-strings/tarball/master) or clone the repository.

## Usage

Once loaded, all string methods are automatically available on `_()` objects and can be used in a chainable manner:

```javascript
// Capitalize
_("hello").capitalize(); // "Hello"

// Convert to camelCase
_("background-color").camelize(); // "backgroundColor"

// Check if blank or empty
_("   ").blank(); // true
_("").empty();    // true

// Strip whitespace
_("  hello world  ").strip(); // "hello world"

// Truncate with custom suffix
_("A long string that needs to be shortened.").truncate(20, '!'); // "A long string th!"

// Parse query strings
_("section=blog&id=45").toQueryParams(); 
// { section: 'blog', id: '45' }

// HTML encoding/decoding
_("<div>Test</div>").escapeHTML(); // "&lt;div&gt;Test&lt;/div&gt;"
```

## Available Methods

| Method | Description |
|--------|-------------|
| `blank(string)` | Returns `true` if the string is empty or contains only whitespace. |
| `camelize(string)` | Converts dashed strings to camelCase (e.g., `foo-bar` → `fooBar`). |
| `capitalize(string)` | Capitalizes the first letter and lowercases the rest. |
| `dasherize(string)` | Replaces underscores with dashes. |
| `empty(string)` | Returns `true` if the string has a length of `0`. |
| `endsWith(string, pattern)` | Checks if the string ends with the given substring. |
| `escapeHTML(string)` | Converts `<`, `>`, and `&` to HTML entities. |
| `include(string, pattern)` | Checks if the string contains the given substring. |
| `startsWith(string, pattern)` | Checks if the string starts with the given substring. |
| `strip(string)` | Removes leading and trailing whitespace. |
| `truncate(string, length, truncation)` | Truncates the string to `length` and appends a suffix (default: `...`). |
| `underscore(string)` | Converts camelCase strings to underscored format. |
| `unescapeHTML(string)` | Reverts HTML entities back to their normal characters. |
| `toQueryParams(string)` | Parses a URI query string into a key/value object. *(Alias: `parseQuery`)* |

## Testing

The project uses [Jasmine](http://jasmine.github.io/) for unit testing. To run the test suite, simply open `spec/runner.html` in any modern web browser.

## Documentation

Full API documentation with inline source code is generated via Docco and available at `docs/underscore.strings.html`.
