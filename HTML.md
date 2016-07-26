1. [Syntax](#syntax)
2. [Doctype & head](#doctype--head)

# Syntax

### indentation
We use soft tabs with 2 spaces. See [[tools|Tools-&-settings]]

### Trailing slash

We don't write a trailing slash in self-closing elements
 
```html
⛔ <br />
⛔ <img src="logo.png" />
✅ <br>
✅ <link rel="stylesheet" href="css/style.css">
```

### Closing tags

Closing tags are optional for some elements, but we use closing tags at all times for readability

⛔ DON'T
```html
<ul>
    <li>Lorem
    <li>Ipsum
</ul>
```
✅ DO
```html
<ul>
    <li>Lorem</li>
    <li>Ipsum</li>
</ul>
```

### Double quotes
Use double quotes around attributes at all times
```html
⛔ <div class=wrapper>
✅ <div class="wrapper">
```

### Indentation
Indent nested elements, except for inline elements.

⛔ DON'T
```html
<ul><li>Lorem <strong>ipsum</strong></li></ul>
```
✅ DO
```html
<ul>
  <li>Lorem <strong>ipsum</strong></li>
</ul>
```

# Doctype & head

### Doctype

The minimal structure of a HTML document is:

```html
<!DOCTYPE html>
<html>
  <head>
    <title></title>
  </head>
  <body>
  </body>
</html>
```